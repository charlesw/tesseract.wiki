The following differ from [[Compiling-Tesseract-and-Leptonica]] in that they use vcpkg to manage the dependencies. The main benefit of this is that it's possible to compile tesseract against the leptonica dll rather than statically linking leptonica into tesseract which increases file size (since the leptonica dll is still required). 

Note: While I have tried this against Tesseract 4.0's official released source I haven't yet tried it against the recently released 4.1 source so your mileage may very.

1. Install Visual Studio 2017 & CMake
2. Install [vcpkg](https://github.com/Microsoft/vcpkg/) 
	* Note: I also set an environment variable VCPKG_HOME to this directory and added it to path for convenience
	
3. Build Leptonica:
	```
	vcpkg install giflib:x86-windows-static libjpeg-turbo:x86-windows-static liblzma:x86-windows-static libpng:x86-windows-static tiff:x86-windows-static zlib:x86-windows-static
	vcpkg install giflib:x64-windows-static libjpeg-turbo:x64-windows-static liblzma:x64-windows-static libpng:x64-windows-static tiff:x64-windows-static zlib:x64-windows-static
	git clone https://github.com/DanBloomberg/leptonica.git & cd leptonica	
	mkdir vs15-x86 & cd vs15-x86
	cmake .. -G "Visual Studio 15 2017" -A Win32 -DCMAKE_TOOLCHAIN_FILE=%VCPKG_HOME%\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x86-windows-static -DCMAKE_INSTALL_PREFIX=..\..\build\x86
	cmake --build . --config Release --target install
	mkdir vs15-x64 & cd vs15-x64
	cmake .. -G "Visual Studio 15 2017 Win64" -DCMAKE_TOOLCHAIN_FILE=%VCPKG_HOME%\scripts\buildsystems\vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static -DCMAKE_INSTALL_PREFIX=..\..\build\x64
	cmake --build . --config Release --target install
	```
	
	Note: In order to build the leptonica dll statically you'll also need to patch CMakeLists.txt to include liblzma.
	
	CMakeLists.txt:
	
	Add ``find_package(LIBLZMA)`` at line 55, after find_package(ZLIB).
	
	src\CMakeLists.txt:
	
	Add:
	```
	if (LIBLZMA_LIBRARY)
		target_include_directories  (leptonica PUBLIC ${LIBLZMA_INCLUDE_DIR})
		target_link_libraries       (leptonica ${LIBLZMA_LIBRARY})
	endif()
	```
4. Build Tesseract:
	```	
	git clone https://github.com/tesseract-ocr/tesseract.git
	cd tesserct
	git checkout -b 4.0.0 4.0.0
	mkdir vs15-x86 & cd vs15-x86
	cmake .. -G "Visual Studio 15 2017" -DCMAKE_INSTALL_PREFIX=..\..\build\x86
	cmake --build . --config Release --target install
	mkdir vs15-x64 & cd vs15-x64
	cmake .. -G "Visual Studio 15 2017 Win64" -DCMAKE_INSTALL_PREFIX=..\..\build\x64
	cmake --build . --config Release --target install
	```