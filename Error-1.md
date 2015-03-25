This error occurs should the tesseract engine fail during initialization. 

### Common reasons are:

* Tesseract 3.02 will ignore the specified language data path if the ``TESSDATA_PREFIX`` environment variable is defined, and use this value instead (See [Issue 103](https://github.com/charlesw/tesseract/issues/103)).
* The language data path does not exist or doesn't hold language data files for the requested language.
* The language data doesn't reside in a folder that named ``tessdata`` (see [Issue #148](https://github.com/charlesw/tesseract/issues/148)).
* The language data path ends in a ``/`` or ``\`` character.
* The language data does exist but was built for a different version of tesseract or is otherwise corrupt.

### Further diagnosis

While Tesseract only returns a success / fail response, it does however write out a lot more information about why the operation failed to standard output which can be used to diagnose the error.

If you still cannot resolve the issue please file an issue including what the language, data path, and engine mode parameters are and all the text written to the standard output.