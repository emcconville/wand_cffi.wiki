Development Notes
-----------------

Create a common low-level interface to access MagickWand C-API through [CFFI][cffi].

Natural changes between versions of MagickWand, and with a mob features/delegates, creates a difficult run-time library. Rather than building a nest of if/in/or/else statements, this project asks the system's compiler to pre-process `<wand/MagickWand.h>`, and generates local file for reuse with `FFI.cdef`'s JIT.

Status
======

 - [x] Linux Support
 - [x] OS X Support
 - [x] Windows (with Visual C++'s `CL` utility)
 - [ ] Python helpers for common FFI bindings
 - [ ] A strong(er) reference management system
 - [ ] Allow for local overwrite
 - [ ] Speed-up init FFI.cdef


 [cffi]: http://cffi.readthedocs.org/en/latest/
