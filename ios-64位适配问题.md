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


5. 根据上述改变，官方文档 64-Bit Transition Guide for Cocoa Touch给出如下7步:

_*     不要将长整型long赋值给整型int (64-bit上会导致数据丢失);_

_*     不要将指针类型pointer赋值给整型int (64-bit导致地址数据丢失)_

_*     留意数值计算(掩码计算,无符号整数和有符号整数同时使用等)_

_*     留意对齐方法带来的变化_

_*     32-bit到64-bit之间数据转化(通过网络传递的用户数据，可能同时存在于32-bit和64-bit的环境下)_

_*     重写汇编代码_

_*     不要在可变参数方法和不可变参数方法之前进行强制转化_





参考：
[iOS应用如何实现64位的支持](http://www.codeceo.com/article/ios-64-bit.html)