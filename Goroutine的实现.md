# 并发(concurrency)和并行(parallelism)的关系

[并发和并行的关系](https://zhuanlan.zhihu.com/p/22297799)

Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once
* 并发是在同一时间处理（dealing with）多件事情。
* 并行是在同一时间做（doing）多件事情。
并发的目的在于把单个 CPU 的利用率使用到最高。并行则需要多核的支持。

**不以共享内存通信，而以channel通信来共享内存**

[参考文章1](http://www.sizeofvoid.net/goroutine-under-the-hood/)

[参考文章2](https://www.zhihu.com/question/20862617)