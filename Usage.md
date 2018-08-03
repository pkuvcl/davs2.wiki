## Windows
### 运行方法
#### Virtual Studio
1. 将VS设置为对应的平台（32/64）的版本
2. 在项目设置中添加调试参数
3. 以调试模式运行项目
#### 命令行
1. 进入可执行文件目录中
2. 执行`davs2.exe -i 'path/to/test.avs2' -o 'path/to/output.yuv' [--other-options]`

## Linux
### 运行方法
1. 进入可执行文件目录中
2. 执行`./davs2 -i 'path/to/test.avs2' -o 'path/to/output.yuv' [--other-options]`

## Run Options
### 参数介绍
|参数 |	简称 |	含义
|:-|:-|:-|
|--input=test.avs |	-i test.avs |	设置输入的AVS2文件|
|--output=dec.yuv |	-o dec.yuv |	设置输出的YUV文件|
|--psnr=rec.yuv |	-r rec.yuv |	设置参考的YUV文件|
|--threads=N |	-t N |	 设置使用线程数量（默认为1）|
|--md5=M |	-m M |	设置用于参考的MD5校验码|
|--verbose |	-v |	逐帧解码（默认开启）|
|--help |	-h |	打印帮助信息|

### Params
|Parameter |	Alias |	Result|
|:-|:-|:-|
|--input=test.avs |	-i test.avs |	Setting the input bitstream file|
|--output=dec.yuv |	-o dec.yuv |	Setting the output YUV file|
|--psnr=rec.yuv |	-r rec.yuv |	Setting the reference reconstruction YUV file|
|--threads=N |	-t N |	Setting the threads for decoding (default: 1)|
|--md5=M |	-m M |	Reference MD5, used to check whether the output YUV is right|
|--verbose |	-v |	Enable decoding status every frame (Default: Enabled)|
|--help |	-h |	Showing this instruction|