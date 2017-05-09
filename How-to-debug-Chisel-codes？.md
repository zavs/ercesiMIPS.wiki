# 1. 如何调试遇到的错误？
一般要从第一个错误开始调试，因为后面的错误可能是前面的错误引起的。  
所以要控制台输出中找到第一个错误位置，仔细找到是哪个文件出现的错误，看错误在第几行。  
注意有的时候所报错误的.scala文件名并不是我们工程中有的文件名，这些文件是Chisel提供的，不用管这些文件错误，我们找到第一个是自己工程中文件名的错误。  
常见错误是拼写错误，Chisel是区分大小写的，所以信号名经常写错。  
另一种常见错误是语法错误，请大家对照Tutorial手册中给出的正确语法。  

***

# 2. 如何避免Chisel3语法变化导致的警告？
## 2.1 声明寄存器
原语法：val pc = Reg(init = 0.U(30.W))  
现语法：val pc = RegInit(0.U(30.W))（复位为0） 或val pc = Reg(UInt(30.W))（不复位）  
使用原语法会报一个警告：  
DatPath.scala:40: method apply in object Reg is deprecated: Use Reg(t), RegNext(next, [init]) or RegInit([t], init) instead  
[warn]      val pc = Reg(init = 0.U(30.W))  
[warn]                ^  
[warn] one warning found  

## 2.2 端口方向翻转
原语法：val dat           = new DatToCtlIo().flip()  
现语法：val dat           = Flipped(new DatToCtlIo)  
使用原语法会报一个警告：  
[info] [0.002] Elaborating design...  
[warn] CtlPath.scala:44: Flipped(Data) should be used over Data.flip in class SingleCycle.CtlPath  
[info] [0.195] Done elaborating.  
[info] [0.000] Elaborating design...
[warn] CtlPath.scala:44: Flipped(Data) should be used over Data.flip in class SingleCycle.CtlPath
[info] [0.016] Done elaborating.  

  