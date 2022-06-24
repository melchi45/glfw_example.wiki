Welcome to the glfw_example wiki!

### ARM windows issue

Basically it can be with arm-windows option on the vcpkg.

Currently, The vcpkg was supported arm core CPU with arm-windows  like surface arm.

First, you have to compiled with arm-windows option for dependency libraries on vcpkg like this:

.\vcpkg install ffmpeg:arm64-windows sdl2:arm64-windows pthread:arm64-windows glew:arm64-windows glfw3:arm64-windows zlib:arm64-windows

Second, I think my cmake files those is not define for arm-windows environment. So, you have to add ARM64 environment for cmake files of vcpkg binary directory.

Good luck to you!