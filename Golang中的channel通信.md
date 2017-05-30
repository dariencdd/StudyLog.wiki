# channel的作用

(1) channel可以用作主(main)和子(goroutine)之间数据同步

(2) 当发送完毕后，可以用close关闭发送

(3) 单方向channel, out  chan <- int 和 in <- chan int，用作函数参数应当有所区别 

```golang

for _, f := range filenames {
     go func(f string) {  // 在循环体内的匿名，当处在goroutine中时，得将循环的参数显示传递给匿名函数
            _, err := thumbnail.ImageFile(f)
            errors <- err
    }(f)
}

```

(4) 通过channel buffer来进行简单的限速

```golang
var tokens = make(chan struct{}, 20)
func crawl(url string) []string { 
    fmt.Println(url)
    tokens <- struct{}{} // 发送一个channel
    err := links.Extract(url)   //限制这个速率
    <-tokens // 释放channel
    if err != nil {
        log.Print(err)
    }
    return list
}
```

(5) select监听多个channel

(6) 聊天服务

a: broadcast 是服务端处理各个不同的msg

b: clientWriter 是往每个client中发送对应的消息

```golang
package main

import (
	"bufio"
	"fmt"
	"log"
	"net"
)

func main() {
	listener, err := net.Listen("tcp", "localhost:8000")
	if err != nil {
		log.Fatal(err)
	}

	//这个broadcaster是共享的
	go broadcaster() //这个不能放在for循环里面，否则每个请求过来都会执行一遍，会造成里面的map[client][boll]不统一

	for {
		conn, err := listener.Accept() //等待连接请求,阻塞在这里
		if err != nil {
			log.Print(err)
			continue
		}
		go handleConn(conn)
	}

}

func handleConn(conn net.Conn) {
	ch := make(chan string)   //每个channel都有一个自己，唯一表示自己的channel
	go clientWriter(conn, ch) //每个客户端都在打印ch中的消息

	who := conn.RemoteAddr().String()
	fmt.Println("who:", who)
	ch <- "You are" + who
	message <- who + "has arrived" //先给其他人发消息，再把自己写入enter
	entering <- ch                 //channel写入另一个channel，因为ch是引用类型，

	input := bufio.NewScanner(conn) //等待客户端的数据
	//fmt.Println("111")
	for input.Scan() { //等待客户端写入，只要客户端不安ctrl+c，可以一直写
		message <- who + ": " + input.Text()
	}
	leaving <- ch //结束了发的channel
	message <- who + "has left"
	conn.Close()
}

func clientWriter(conn net.Conn, ch <-chan string) {
	for msg := range ch { //如果ch为空会一直阻塞
		fmt.Fprintln(conn, msg) //将msg写入conn
	}
}

//client是个单项写channel，send out
type client chan<- string

var (
	entering = make(chan client) //新来时发送的channel
	leaving  = make(chan client)
	message  = make(chan string) //消息channel
)

func broadcaster() { //每个客户都在读这个函数
	clients := make(map[client]bool) //存储新来的用户conn，这个map不能用作全局
	for {
		select { //类似于是listen.Accept，这里是阻塞的
		case msg := <-message: //所有的消息都在这个message中
			for cli := range clients { //这里不阻塞，这是对一个map循环
				cli <- msg //channel是引用类型
			}
		case cli := <-entering:
			clients[cli] = true
		case cli := <-leaving: //这个cli也是channel
			delete(clients, cli)
			close(cli)
		}

	}
}


```



