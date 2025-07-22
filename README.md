# JVMBasic

1. JVM 内存结构

堆内存（Heap）：年轻代（Eden、Survivor区）、老年代的划分和作用
方法区（Method Area）：存储类信息、常量池、静态变量等
栈内存（Stack）：虚拟机栈、本地方法栈的工作原理
程序计数器（PC Register）和直接内存

2. 垃圾回收（GC）

垃圾回收算法：标记-清除、复制、标记-整理、分代收集
垃圾收集器：Serial、Parallel、CMS、G1、ZGC、Shenandoah等
GC调优：参数配置、性能监控、问题排查

3. 类加载机制

类加载过程：加载、链接（验证、准备、解析）、初始化
类加载器：启动类加载器、扩展类加载器、应用程序类加载器
双亲委派模型和自定义类加载器

4. 字节码与执行引擎

字节码结构：class文件格式、字节码指令
执行引擎：解释执行、即时编译（JIT）
方法调用：静态分派、动态分派、虚方法表

5. JVM 调优与监控

JVM 参数配置：内存参数、GC参数、JIT编译参数
性能监控工具：jstat、jmap、jstack、VisualVM、JProfiler
内存泄漏分析和性能瓶颈定位

6. 并发与线程安全

JMM（Java内存模型）：可见性、有序性、原子性
锁机制：synchronized、volatile、CAS操作
线程状态和线程安全在JVM层面的实现