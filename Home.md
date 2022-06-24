Welcome to the glfw_example wiki!

### ARM windows issue

Basically it can be with arm-windows option on the vcpkg.

Currently, The vcpkg was supported arm core CPU with arm-windows  like surface arm.

First, you have to compiled with arm-windows option for dependency libraries on vcpkg like this:

.\vcpkg install ffmpeg:arm-windows sdl2::arm-windows pthread::arm-windows glew:arm-windows glfw3:arm-windows zlib:arm-windows

Second, I think my cmake files those is not define for arm-windows environment. So, you have to add ARM64 environment for cmake files of vcpkg binary directory.

Good luck to you!