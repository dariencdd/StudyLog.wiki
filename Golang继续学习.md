# golang中函数、方法、接口学习
## 接口抽象方法
学习和使用接口，接口作为一种抽象的类型，有哪些应用技巧
```golang
type Track struct{
   Title string
   Artist string
   Album string
   Year int
   Length time.Duration
}

type customeSort struct{
    t []*Track
    less func(x, y *Track)bool
}
```