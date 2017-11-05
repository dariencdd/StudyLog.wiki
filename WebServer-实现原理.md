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

# http framework（go 为什么天生支持高并发）

## 最简易的web server(两行代码)

```
package main

import (
	"fmt"
	"net/http"

)
//这个r为什么是*指针,因为r比较大的结构体，传指针能节省开销, 而ResponseWriter底层只是一个接口,
func sayhelloName(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "hello go program")
}

func main() {
	//sayhelloName 其实就是handle, 程序从上往下执行
	http.HandleFunc("/test", sayhelloName)   //sayhelloName是函数，将函数作为参数传进去
	http.ListenAndServe(":9000", nil) //端口前加冒号, ListenAndServ()第二个参数是handler，不传调DefaultServeMux
	//http.HandleFunc("/test", sayhelloName) //sayhelloName是函数，将函数作为参数传进去，这个函数执行不了，上面是无线循环，不会走到下面执行

}
```

以最简单的例子来讲解：

1. ListenAndServe(addr string, handler Handler)
2. Handler的类型

```
type Handler interface{
	ServeHttp(w ResposeWriter, r *Request)
}

```
ListenAndServe根据addr和hander构建一个server struct{}，然后再调server.ListenAndServe, 如下：

```
func ListenAndServe(addr string, handler Handler) error {
	server := &Server{Addr: addr, Handler: handler}
	return server.ListenAndServe()
}
//后面再调用
func (srv *Server) ListenAndServe() error {
	addr := srv.Addr
	if addr == "" {
		addr = ":http"
	}
	ln, err := net.Listen("tcp", addr)   //监听端口
	if err != nil {
		return err
	}
	return srv.Serve(tcpKeepAliveListener{ln.(*net.TCPListener)})
}

在srv.Serve中有个for无限循环，用来接收请求，
for {
	c, err := listen.Accept()
	srv, err := newConn()
	go srv.Serv(ctx)             
	
}
 这样每一个请求都是一个新的goroutine，相互不影响
 
 接下来serve里面解析request，根据url 映射处理的handler

```

**高并发的关键所在**

每一个外部请求都在一个新的goroutine中处理

3. Http.HandleFunc("\", sayhelloName) 这儿函数就是注册路由
4. 路由结构

```
	type ServeMux struct {
		mu    sync.RWMutex
		m     map[string]muxEntry
		hosts bool // whether any patterns contain hostnames
	}
	type muxEntry struct {
		explicit bool
		h        Handler
		pattern  string
	}
 
```
5. http.HandleFunc()调用方式

```
第一步：
func HandleFunc(pattern string, handler func(ResponseWriter, *Request)) {
	DefaultServeMux.HandleFunc(pattern, handler)  //调用默认的servemux的函数
}
第二步：
func (mux *ServeMux) HandleFunc(pattern string, handler func(ResponseWriter, *Request)) {
	mux.Handle(pattern, HandlerFunc(handler))  //注册路由
}
上面做了类型转换，因为第二个参数得是Handler类型，但是传入的参数没有实现ServeHTTP，所以不是，转换成了HandlerFunc类型，HandlerFunc实现了ServeHTTP,所以它是Handler类
type HandlerFunc func(ResponseWriter, *Request)
func (f HandlerFunc) ServeHTTP(w ResponseWriter, r *Request) {
		f(w, r)  //这个handler就是调用自己
}
第三步：
在mux.Handle中将pattern和hander写入 DefaultServeMux中
var DefaultServeMux = &ServeMux{}, url和路由都被写了进去

```


## 次简易的web serve(一行代码)


```
package main

import (
	"fmt"
	"net/http"
)

type MyMux struct {
}

func (p *MyMux) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	if r.URL.Path == "/" {
		sayHelloName(w, r)
		return
	}
	return
}

func sayHelloName(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "hello new one: %s", "hello")
}

func main() {
	mux := &MyMux{}
	http.ListenAndServe(":8000", mux)
}
	
```

1. ListenAndServe中的参数Handler自己实现，不在调用DefaultServeMux了

## 一般情况下的web serve(两行，不适用DefaultServeMux)

```
package main

import (
	"io"
	"log"
	"net/http"
	"os"
)

func main() {
	mux := http.NewServeMux() //handle注册到mux中
	
	mux.HandleFunc("/hello", sayHello) //http.HandleFunc()里面也是调用mux.Handle实现的
	mux.Handle("/hello", http.HandlerFunc(sayHello)) //这里做了个类型转换
	http.ListenAndServe("8080",mux)     //第二个参数为handle，这个handle必须实现ServeHTTP这个接口
	if err != nil {
		log.Fatal(err)
	}

}

func sayHello(w http.ResponseWriter, r *http.Request) {
	io.WriteString(w, "hello")
}

```
1. 这里new一个ServeMux()，然后在自己注册到自己的ServeMux中


## 稍复杂情况，自定义server，写入自己的mux中，不再存入标准库中的ServMux

```
package main

import (
	"io"
	"net/http"
)

var mux map[string]func(http.ResponseWriter, *http.Request)

func main() {
	//相当于http.ListenAndServe()
	server := http.Server{
		Addr:    ":8080",
		Handler: &myHandler{},
	}
	err := server.ListenAndServe() //http.ListenAndServe底层实现了server, 这里自己实现
	mux = make(map[string]func(http.ResponseWriter, *http.Request))
	mux["/hello"] = sayHello
	mux["/bye"] = sayBye
}

type myHandler struct{}

func (*myHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	if h, ok := mux[r.URL.String()]; ok {
		h(w, r)
		return
	}
	io.WriteString(w, "url: "+r.URL.String())
}

func sayHello(w http.ResponseWriter, r *http.Request) {
	io.WriteString(w, "hello world")
}

func sayBye(w http.ResponseWriter, r *http.Request) {
	io.WriteString(w, "say bye")
}

```

1. 自己写一个Serve，并且不用serveMux,直接根据request来调用Handler

### 标准库中代码，当ListenAndServe()中handler为nil时，默认去DefaultServeMux中去取，如果传入了，最终会调到传入的Handler


```
//此代码在go srv.serve()里面，说明还是在不同的goroutine中
func (sh serverHandler) ServeHTTP(rw ResponseWriter, req *Request) {
    handler := sh.srv.Handler
    if handler == nil {
        handler = DefaultServeMux
    }
    if req.RequestURI == "*" && req.Method == "OPTIONS" {
        handler = globalOptionsHandler{}
    }
    handler.ServeHTTP(rw, req)
}

```


