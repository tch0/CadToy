# CadToy

CadToy 是一个使用 C++20 和 OpenGL 开发的 2D CAD 原型程序，主要用于验证 CAD 核心架构与交互设计想法（几何计算、实体数据库、图形缓存与渲染、非模态命令交互框架、选择交互、Undo/Redo 等）。项目以学习和验证为目的，功能尚未完善，也不保证稳定性。

详细设计见 [Docs/CoreDesign.md](Docs/CoreDesign.md)，开发过程与 TODO 见 [Docs/Research.md](Docs/Research.md)。

## 当前功能

- 绘图：直线（`LINE` / `L`）、圆（`CIRCLE` / `C`）
- 画布：栅格、坐标轴、缩放平移、十字光标、正交模式、橡皮线预览
- 选择：单选、窗口/交叉窗口选择，预选与选中高亮
- 命令：命令注册、别名、前缀补全、命令历史、快捷键
- 文件：新建/打开/保存/另存为/关闭/退出，文件格式为 JSON（`.cad.json`）
- 图层：图层管理器（新建、删除、重命名、置为当前、冻结、锁定等）
- 编辑支持：Undo/Redo、重生成（`REGEN`）
- 界面：ImGui 界面、中英文切换、DPI适配与字体配置

## 尚未实现

- 更多绘图与编辑命令（ARC、ELLIPSE、MOVE、ERASE 等）
- 对象捕捉、夹点编辑、动态输入
- 多段线、块、标注、图案填充、线型渲染
- 空间索引与大规模实体性能优化

## 技术栈

- 语言/标准：C++20
- 构建：CMake（≥ 3.16）
- 图形：OpenGL 3.3 Core、glad、GLFW
- UI：ImGui、ImFileDialog、stb
- 数学/序列化/工具：glm、rapidjson、magic_enum
- 编译器：GCC、Clang、MSVC 2022、Clang-cl
- 平台：Windows、Linux（macOS 理论上应可编译通过，但未验证）

## 目录结构

```
tchCadToy/         应用层：入口、UI、命令、交互、渲染、文档、Undo
tchDatabase/       数据库与实体（DbObject / DbEntity / DbLayer 等）
tchGeometry/       几何图元与几何算法
tchInterface/      图形引擎 / 图形数据缓存接口
tchPlatform/       平台相关封装
Docs/              设计文档
3rdparty/          第三方库源码与预构建脚本
3rdparty-src/      由 3rdparty 安装得到、参与编译的第三方源码（imgui 等）
3rdparty-install/  第三方库安装目录（头文件 / 库）
res/               资源与图标
fonts/             字体
sysconfig/         构建时生成的系统配置头文件模板
```

## 编译方式

要求：CMake ≥ 3.16、支持 C++20 的编译器；Python 3 可选（仅重新生成图标枚举时需要）。

第三方库以 Git 子模块的形式放在 `3rdparty/` 下，编译前需要先获取其源码。可以在克隆仓库时递归签出：

```sh
git clone --recursive <repository-url> CadToy
```

如果仓库已经克隆到本地，那么在项目根目录执行：

```sh
git submodule update --init --recursive
```

先构建并安装第三方库：

```sh
cd 3rdparty
mkdir build
cd build
cmake .. [-G "Some Generator"] [-DCMAKE_BUILD_TYPE=Release]
cmake --build . [--config=Release]
cmake --install .
```

该步骤会把需要同项目源码一同编译的第三方源码（imgui、ImFileDialog、stb 等）安装到 `3rdparty-src/`，并把提前编译的其他库的头文件以及二进制安装到 `3rdparty-install/`。

再构建主项目：

```sh
cd project-root
mkdir build
cd build
cmake .. [-G "Same Generator as above"] [-DCMAKE_BUILD_TYPE=Release]
cmake --build . [--config=Release]
```

构建产物位于 `build/publish/`（Windows 下为 `tchCadToy.exe`）。构建完成后，`fonts/` 和 `res/` 会自动复制到可执行文件所在目录。

### 编译示例

配置方式取决于 CMake 的生成器类型：Makefiles、Ninja、MinGW Makefiles 等属于单配置生成器，通过 `-DCMAKE_BUILD_TYPE` 指定 Debug/Release；Visual Studio、Xcode 等多配置生成器会忽略 `-DCMAKE_BUILD_TYPE`，需要在构建和安装时通过 `--config` 指定配置。`3rdparty/` 和主项目应使用相同的生成器与编译器。

**MSVC（Visual Studio 2022，多配置生成器；需要 CMake ≥ 3.21）**

```sh
# 构建并安装第三方库
cd 3rdparty
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
cmake --install build --config Release

# 构建主项目
cd ..
cmake -S . -B build -G "Visual Studio 17 2022" -A x64
cmake --build build --config Release
```

**GCC（MinGW Makefiles，单配置生成器）**

```sh
# 构建并安装第三方库
cd 3rdparty
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build

# 构建主项目
cd ..
cmake -S . -B build -G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

**GCC（Linux，Ninja，单配置生成器）**

```sh
# 构建并安装第三方库
cd 3rdparty
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
cmake --install build

# 构建主项目
cd ..
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

说明：

- Debug 构建时，多配置生成器将 `--config Release` 改为 `--config Debug`；单配置生成器将 `-DCMAKE_BUILD_TYPE=Release` 改为 `-DCMAKE_BUILD_TYPE=Debug`。
- 使用 Ninja + MSVC 时同样属于单配置生成器，需要通过 `-DCMAKE_BUILD_TYPE` 指定配置；在 Windows 上，请在 Visual Studio 开发者命令行环境中执行，以确保能找到 `cl.exe`。

## 使用

启动程序后，在命令栏输入命令或别名并按回车执行，例如 `L` / `LINE` 绘制直线、`C` / `CIRCLE` 绘制圆；具体提示会显示在命令行中。`TEST` 命令包含一些内置测试程序。

## 编辑器集成

使用 VSCode + clangd 进行开发。项目已包含 `.clangd` 和 `.vscode/settings.json` 配置，安装 clangd 插件并打开项目后即可使用，具体使用方法见这两个文件中的注释。
