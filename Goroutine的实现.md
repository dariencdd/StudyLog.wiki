# 并发(concurrency)和并行(parallelism)的关系

[并发和并行的关系](https://zhuanlan.zhihu.com/p/22297799)

Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once
* 并发是在同一时间处理（dealing with）多件事情。
* 并行是在同一时间做（doing）多件事情。
并发的目的在于把单个 CPU 的利用率使用到最高。并行则需要多核的支持。

**不以共享内存通信，而以channel通信来共享内存**

# 线程、携程、上下文之间的关系，之间的调度

```
M 代表系统线程，G 代表 goroutine，P 代表 context。
1、当发生系统调用时，线程会阻塞，同时会唤醒一个新的线程去执行它的goroutine
2、发生goroutine调用时，程序可能会阻塞，但是不会阻塞线程

```
[参考文章1](http://www.sizeofvoid.net/goroutine-under-the-hood/)

[参考文章2](https://www.zhihu.com/question/20862617)