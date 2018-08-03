### Windows
#### Virtual Studio
1. Make sure your VS is under correct platform (x86/x64)
2. Add command arguments from debugging settings under configuration properties
3. Run as debug model
#### CMD
1. Step into project dir
2. Run `davs2.exe -i 'path/to/test.avs2' -o 'path/to/output.yuv' [--other-options]`

### Linux
1. Step into project dir
2. Run `./davs2 -i 'path/to/test.avs2' -o 'path/to/output.yuv' [--other-options]`