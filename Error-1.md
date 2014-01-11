This error occurs should the tesseract engine fail during initialization. 

### Common reasons are:

* The language data path does not exist or doesn't hold language data files for the requested language.
* The language data path ends in a ``/`` or ``\`` character.
* The language data does exist but was built for a different version of tesseract or is otherwise corrupt.

### Further diagnosis

While Tesseract only returns a success / fail response, it does however write out a lot more information about why the operation failed to standard output which can be used to diagnose the error.

If you still cannot resolve the issue please file an issue including what the language, data path, and engine mode parameters are and all the text written to the standard output.