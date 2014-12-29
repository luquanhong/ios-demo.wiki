要求：
* Xcode 5.0.1开始支持编译32-bit和64-bit的Binary；
* 同时支持32-bit和64-bit，我们需要选择的minimum deployment target为 iOS 5.1.1；
* 64-bit的Binary必须运行在支持64-bit的CPU上，并且最小的OS版本要求是 7.0.3；



1. 有返回类型为float的，一定记得改为CGFloat，否则在64位真机上运行会出错。

2. 将你的项目设置改换到支持iOS6或更高。如果你的iOS版本低于6，你无法生成64位的app

3. 将Architectures build设置改为“Standard Architectures (including 64-bit)

4. mach-o是Mach Object的缩写，是OS X/iOS系统上可执行文件，目标文件，动态库，coredump的文件格式。
otool -h file  
magic:“魔数”，用来标示该文件是32bit还是64bit,其中0xFEEDFACE表示32bit，0xFEEDFACF表示64bit。占4个字节。







参考：
[iOS应用如何实现64位的支持](http://www.codeceo.com/article/ios-64-bit.html)