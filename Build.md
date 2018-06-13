**目前仅支持64位Windows + Visual Studio 2017**
1. 安装[CUDA Toolkit 9.2](https://developer.nvidia.com/cuda-downloads);
2. 使用[vcpkg](https://github.com/Microsoft/vcpkg) 安装以下依赖:
* assimp
* stb
* imgui
* lz4
* glew
* glfw3
* glm
* EntityX
2. clone这个仓库;
3. 下载[依赖](https://github.com/dtcxzyw/Camera/releases/download/tmp/CameraDeps.7z)，并解压至Repo文件夹;
4. 打开Camera.sln并生成解决方案。