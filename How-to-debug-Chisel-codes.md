# 1. 如何调试？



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

# 3. 常见问题
## 3.1 scala文件中语句的描述顺序有何要求？
回顾一下Verilog中的always语句，一个module内部的always全部是并行执行的，这是硬件的根部特征，所以在Verilog中所有always语句的前后顺序是没有关系的。  
Chisel也是类似的思想，所以描述时不用考虑前后关系，Chisel会按照每行语句的信号赋值关系，正确产生符合数据流的电路。  
## 3.2 设计文件与测试文件的区别？
一般工程中，设计文件放在main目录下，其语法必须使用Chisel语法格式撰写；  
而测试文件放在test目录下，其语法使用Scala语法撰写。
所以两者的根本区别在于语法格式，因为设计文件是要生成电路的，所以必须用Chisel描述；而测试文件相当testbench，不用生成电路只是用来产生测试激励，所以用scala描述即可。Scala可以提供丰富的语句，让我们进行读写文件等复杂操作。  
大家不用专门学习scala，因为我们的测试文件基本不用修改。
  