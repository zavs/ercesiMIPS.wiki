# 如何调试遇到的错误？

***

# 如何避免Chisel3语法变化导致的警告？
## 声明寄存器：
原语法：val pc = Reg(init = 0.U(30.W))  
现语法：val pc = RegInit(0.U(30.W))（复位为0） 或val pc = Reg(UInt(30.W))（不复位）  
使用原语法会报一个警告：  
`
DatPath.scala:40: method apply in object Reg is deprecated: Use Reg(t), RegNext(next, [init]) or RegInit([t], init) instead  
[warn]      val pc = Reg(init = 0.U(30.W))  
[warn]               ^  
[warn] one warning found  
`  