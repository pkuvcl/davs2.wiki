## Windows
### 编译环境
Windows平台下推荐使用Visual Studio 2013或更高版本进行编译
#### VS编译问题
1. 无法执行`*.sh`文件
dAVS2项目执行依赖命令行工具（如`bash`等），项目编译前须在系统`PATH`中配置至少一种可使用的命令行工具。如：在`PATH`中添加`C:\Program Files\Git\bin`路径。

2. 汇编失败
dAVS2需要`yasm`汇编支持，在VS可通过安装`vsyasm`进行修复。推荐安装版本为`v1.2.0`。`vsyasm`下载地址为：[vsyasm-download-page](http://yasm.tortall.net/Download.html)。`vsyasm-1.3.0`版本需要适配性更改，可以使用更改后的[yasm-1.3.0](https://github.com/luofalei/yasm/tree/vs2013)进行安装。安装方式与`vsyasm`压缩版本方式相同。

### 项目编译
1. 使用`VS2013`（或更高）打开`./build/vs2013/davs2.sln`
2. 设置`davs2`为启动项
3. 添加编译选项并编译项目

## Linux
### 编译环境
`dAVS2`编译需要一定的`Linux`依赖库（如`yasm`）支持，可根据编译过程中提示进行安装。

### 项目编译
1. 进入`./build/linux`目录
2. 执行`confiugre`脚本并添加所需参数
3. 执行`make`命令进行编译
4. 执行`make install`命令进行安装（可选）

编译时候可选参数使用`./configure -h`或`./configure --help`查看

## Compile Options
```
Usage: ./configure [options]

Help:
  -h, --help               print this message

Standard options:
  --prefix=PREFIX          install architecture-independent files in PREFIX
                           [/usr/local]
  --exec-prefix=EPREFIX    install architecture-dependent files in EPREFIX
                           [PREFIX]
  --bindir=DIR             install binaries in DIR [EPREFIX/bin]
  --libdir=DIR             install libs in DIR [EPREFIX/lib]
  --includedir=DIR         install includes in DIR [PREFIX/include]
  --extra-asflags=EASFLAGS add EASFLAGS to ASFLAGS
  --extra-cflags=ECFLAGS   add ECFLAGS to CFLAGS
  --extra-ldflags=ELDFLAGS add ELDFLAGS to LDFLAGS
  --extra-rcflags=ERCFLAGS add ERCFLAGS to RCFLAGS

Configuration options:
  --disable-cli            disable cli
  --system-libdavs2     use system libdavs2 instead of internal
  --enable-shared          build shared library
  --enable-static          build static library
  --disable-opencl         disable OpenCL features
  --disable-gpl            disable GPL-only features
  --disable-thread         disable multithreaded encoding
  --disable-win32thread    disable win32threads (windows only)
  --disable-interlaced     disable interlaced encoding support
  --bit-depth=BIT_DEPTH    set output bit depth (8-10) [8]
  --chroma-format=FORMAT   output chroma format (420, 422, 444, all) [all]

Advanced options:
  --disable-asm            disable platform-specific assembly optimizations
  --enable-lto             enable link-time optimization
  --enable-debug           add -g
  --enable-gprof           add -pg
  --enable-strip           add -s
  --enable-pic             build position-independent code

Cross-compilation:
  --host=HOST              build programs to run on HOST
  --cross-prefix=PREFIX    use PREFIX for compilation tools
  --sysroot=SYSROOT        root of cross-build tree

```
