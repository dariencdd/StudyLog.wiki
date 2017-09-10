# ServeMux的结构

```go
type ServeMux struct{
	mu sync.Mutex
	m map[string]muxEntry
}

type muxEntry struct{
	explicit bool   //是否精确匹配
	handler Handler   //Handler 是个interface类型，得实现了它的接口ServeHTTP才算是Handler
}

type Handler interface {
	ServeHTTP(ResponseWriter, *Request)
}

```


# 注册调用DefaultServeMux
main函数中先注册，然后在ListenAndServe(), 例子如下：

```go
func main() {
	/*******************************************
	http.HandleFunc是将handler注册到 DefaultServerMux中,调用流程
	(1)DefaultServeMux.HandleFunc(path, handle)
	(2)DefaultServeMux.Handle(path, HandleFunc(handle)) ,这里面做了个函数类型转换，如下所示
	type HandlerFunc func(ResponseWriter, *Request)
	// ServeHTTP calls f(w, r).
	func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) {
		f(w, r)
	}
	(3) 注册成功，写入了DefaultServeMux里面

	 ************************************************/
	http.HandleFunc("/", Hello)
	http.HandleFunc("/first", First)

	/********************************************************
	（1）根据地址，实例化serve
	(2)调用net.Listen(tcp, add) 监听端口
	(3) 在for循环内accept请求
	(4) 建立一个新的conn
	（5） go c.serve() 并发处理请求
	(6)  在serve()中调用DefaultServerMux，根据request path是否match来选择对应handler执行
	*************************************************** */
	http.ListenAndServe(":8082", nil)  //因为这里的参数handler为nil，所以会调用DefaultServerMux去里面拿handler
}

func Hello(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "hello+"+r.URL.Path)
}

func First(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "first "+r.URL.Path)
}

```
# 自己实现Handler，不走注册流程

``` go
type Hello int
func main() {
	var val Hello
	val = 10
	/****************************************
    //第二个参数是handle类型，这里hanlder已经自己实现了，就不需要注册
	**********************************************/
	http.ListenAndServe(":8082", val)
	
}

//实现自己的handler
func (hello Hello) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	w.Write([]byte(r.URL.Path + "hello"))
	fmt.Fprintf(w, "hello+"+r.URL.Path)
}
```

