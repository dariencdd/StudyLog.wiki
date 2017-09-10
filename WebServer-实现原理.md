# ServeMux的结构

```go
type Handler interface {
	ServeHTTP(ResponseWriter, *Request)
}

type ServeMux struct{
	mu sync.Mutex
	m map[string]muxEntry
}

type muxEntry struct{
	explicit bool   //是否精确匹配
	handler Handler
}

```


# DefaultServeMux
main函数中先注册，然后在ListenAndServe(), 例子如下：

```go
func main() {
        
	http.HandleFunc("/", Hello)
	http.HandleFunc("/first", First)

	http.ListenAndServe(":8082", nil)
	fmt.Println("vim-go")
}

func Hello(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "hello+"+r.URL.Path)
}
func First(w http.ResponseWriter, r *http.Request) {
	fmt.Fprintf(w, "first "+r.URL.Path)
}

```



