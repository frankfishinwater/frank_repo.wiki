[1. Go语言学习](#Go)









Python
Java
JS
Shell

<span id="Go">go程序架构</span>
1. 每个go应用都有一个main包，作为程序的入口；
2. 遍历go程序引入的包，然后按照相反的顺序执行各个包的init函数；
