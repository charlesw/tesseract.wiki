The .net wrapper (this library) needs to load the native tesseract and leptonica libraries. I've written a set of routines based on SQLite dll loading routines that tries to identify the correct version of the dll to load based on the executing CPU architecture with a fallback to the standard .net dll loading mechanism if no dll is found.

## Common reasons are:

1. The Visual Studio 2012 x86 & x64 Runtime is not installed, as detailed on the main readme page these can be found [here](http://www.microsoft.com/en-us/download/details.aspx?id=30679).
2. DotNet may be reporting the wrong architecture, for instance a known issue is that for an Application compiled using the prefer 32-bit flag will report it's running on x64 when running on windows 64-bit OS (see issue #55). A common workaround is to either change the cpu architecture to x86 and/or move the dlls so they are copied directly into your bin directory.
3. Your running this on an unsupported architecture (e.g. ARM).

### Further diagnosis

While you will generally only get a generic ``System.DllNotFoundException`` exception due to the fallback on dotnet's loading routines. We do write a lot of output about the detected architectures and searched paths to the standard trace which will be helpful for figuring out what is going on.

If you cannot resolve the issue please file an issue including the operating system your executing the code on, the target architecture for the entry program, and a copy of the full standard output and trace outputs. Note you'll need to enable System.Diagnostics.Trace output since it's disabled by default.
