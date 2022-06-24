Welcome to the glfw_example wiki!

### ARM windows issue

Basically it can be with arm-windows option on the vcpkg.

Currently, The vcpkg was supported arm core CPU with arm-windows  like surface arm.

First, you have to compiled with arm-windows option for dependency libraries on vcpkg like this:

.\vcpkg install ffmpeg:x64-windows ffmpeg:x86-windows ffmpeg:arm-windows
.\vcpkg install sdl2:x64-windows sdl2:x86-windows sdl2::arm-windows
.\vcpkg install pthreads:x64-windows pthreads:x86-windows pthread::arm-windows
.\vcpkg install glew:x86-windows glew:x64-windows glew:arm-windows
.\vcpkg install glfw3:x86-windows glfw3:x64-windows glfw3:arm-windows
.\vcpkg install zlib:x86-windows zlib:x64-windows zlib:arm-windows

Second, I think my cmake files those is not define for arm-windows environment. So, you have to add ARM64 environment for cmake files of vcpkg binary directory.

Good luck to you!