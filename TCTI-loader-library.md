**NOTE**: this page has been migrated to the tpm2-software repo: https://github.com/tpm2-software/tpm2-tss/wiki/TCTI-loader-library

This is a proposal to add to the core TCTI specification:
- Function symbols for TCTI functions (useful for FFI bindings)
- A function to automate loading and initialization of available TCTI libraries from name / config strings
- A function to automate unloading and finalizing previously allocated TCTIs

# "proper" TCTI functions
The existing tools provided allow for execution of TCTI functions either:
- function invocation through pointers in the TCTI context structure
- macros wrapping above use of function pointers

These are hostile to integration via FFI bindings to higher level languages. Implementor of Rust bindings reported this issue. Similar experience had by implementations / integrations with python.

We propose the addition of functions with the following prototypes:
```
TSS2_RC
Tss2_Tcti_Util_Transmit (TSS2_TCTI_CONTEXT *context,
                         size_t size,
                         const uint8_t *command);
TSS2_RC
Tss2_Tcti_Util_Receive (TSS2_TCTI_CONTEXT *context,
                        size_t *size,
                        uint8_t *response,
                        int32_t timeout);
void
Tss2_Tcti_Util_Finalize (TSS2_TCTI_CONTEXT **context);
TSS2_RC
Tss2_Tcti_Util_Cancel (TSS2_TCTI_CONTEXT *context);
TSS2_RC
Tss2_Tcti_Util_GetPollHandles (TSS2_TCTI_CONTEXT *context,
                               TSS2_TCTI_POLL_HANDLE *handles,
                               size_t *num_handles);
TSS2_RC
Tss2_Tcti_Util_SetLocality (TSS2_TCTI_CONTEXT *context,
                            uint8_t locality);
TSS2_RC
Tss2_Tcti_Util_MakeSticky (TSS2_TCTI_CONTEXT *context,
                           TPM2_HANDLE *handle,
                           uint8_t sticky);
```
NOTE: The addition of `Util_` to the namespace is less than ideal. We cannot use the `Tss2_Tcti` namespace directly however as these identifiers are used for macros in `tss2_tcti.h`. I'm open to suggestions for alternative namespaces.

My current implementation of these functions are simple wrappers around the current TCTI function invocation macros. This includes the sanity tests on various parameters from the macros that the specification may want to require.

# Initialization
Applications using the full set of TCTI features must currently implement the following in order to instantiate a TCTI context:
- discovery: TCTI library and initialization function
- context allocation & initialization

This creates not only duplicate effort (we already have 2 implementations) but could also create incompatibility in TCTI library discovery algorithms. We expect this to be most hazardous for OS vendors that may want to configure their TSS2 plumbing in a way that we haven't anticipated.

The two tasks above can be automated in part or as a single function. The two options presented below are the most logical possibilities. The first includes both the discovery and the context allocation in a single function. The later omits the allocation and presents a context size discovery mechanism built on top of the underlying TCTI. We'll discuss the pros / cons of each approach.

## One Call / Library Allocated
```
TSS2_RC
Tss2_Tcti_Util_Init (const char *name,
                     const char *conf,
                     TSS2_TCTI_CONTEXT **context);
```
By providing a single function that wraps all details of TCTI discovery, instantiation and initialization we provide the most simple interface possible. This function takes the name of the TCTI, a configuration string, and a reference to a reference to a `TSS2_TCTI_CONTEXT` structure.
### Parameters
- name: The name of the TCTI library. The resolution from `name` to library file follows the same rules as the underlying dynamic linker (dlopen on Linux, LoadLibrary on Windows) with one additional rule: A short name may be provided. It must be a substring of the recommended naming of TCTI libraries matching the pattern `libtss2-tcti-<name>.SO`. Also consider allowing use of the string "default", requiring OS provide mechanism to resolve this to some platform default.
- conf: The configuration string passed to the TCTI initialization function.
- context: A `TSS2_TCTI_CONTEXT**` used to pass reference to allocated context back to the caller.

## Two Call / Caller Allocated
If we do not want this library to allocate memory on behalf of the caller then we must provide a size parameter and wrap the size discovery protocol required for TCTI libraries. The function prototype would then be:
```
TSS2_RC
Tss2_Tcti_Util_Init (const char *name,
                     const char *conf,
                     size_t *size,
                     TSS2_TCTI_CONTEXT *context);
```
In this form a NULL value passed as the `context` parameter will cause the function to use the underlying TCTI library to determine the context structure size and pass this back to the caller through `size`.

# Finalization
This new initialize function must be paired with a new `Finalize` function. This function is required as a mechanism to clean up any resources reserved or allocated by the `Init` function. This function is separate from the `finalize` function from a specific TCTI.

## Prototype
```
void Tss2_Tcti_Util_Finalize (TSS2_TCTI_CONTEXT *context);
```

## Two Call / Caller Allocated
In the case where `Tss2_Tcti_Util_Init` *does not* allocate memory for the created context, this new `Finalize` function needs only to clean up after the `Tss2_Tcti_Util_Init` function. There is nothing preventing us from requiring this function also call the `finalize` function from the TCTI instance as well (I see no down side). If we do this we will save the caller an additional function call. They must still however deallocate the associated context:
```
Tss2_Tcti_Util_Finalize (ctx);
free (ctx);
```

## One Call / Library Allocated
If Init does allocations for the TCTI context, then `Finalize` must deallocate this memory *and* cleanup after `Tss2_Tcti_Util_Init`. Additionally this function must call the associated `finalize` function from the TCTI *before* deallocating the context. The caller will be responsible only for calling the `Tss2_Tcti_Util_Finalize` function in this case.