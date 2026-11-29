# 基础命令
## go 命令
1. go env
go env 命令用于显示当前 Go 语言的环境配置参数，这些参数会影响 Go 工具的编译、依赖管理和其他行为。

以下是常见参数的含义：
**（1）核心参数**
2. `GOARCH` 目标 CPU 架构，如 `amd64`、`arm64`、`386` 等。决定编译后的二进制文件支持的处理器类型。
3. `GOOS` 目标操作系统，如 `linux`、`windows`、`darwin`（macOS）、`android` 等。用于交叉编译不同平台的程序。
4. `GOROOT` Go 语言的安装路径，例如 `/usr/local/go`。包含标准库和工具链。
5. `GOPATH` （旧版）工作区目录，存储项目代码、依赖和编译文件（如 `$HOME/go`）。Go 1.11+ 推荐使用 Go Modules 替代。
6. `GOMODCACHE` Go Modules 的依赖缓存路径，默认是 `$GOPATH/pkg/mod`。

**（2）依赖管理**
7. `GOPROXY` 模块代理地址，用于加速依赖下载（如 `https://goproxy.cn,direct`）。国内常用镜像源解决网络问题。
8. `GOMOD` 当前项目的 `go.mod` 文件路径。若值为 `/dev/null`，表示未启用 Go Modules。
9. `GO111MODULE` 控制是否启用 Go Modules：
    • `auto`: 自动判断（项目有 `go.mod` 时启用）。
    • `on`: 强制启用。
    • `off`: 禁用（使用 `GOPATH` 模式）。

**（3）编译与调试**
10. `CGO_ENABLED` 是否启用 CGO（`0` 禁用，`1` 启用）。禁用时无法调用 C 代码。
11. `GODEBUG` 调试选项，例如 `gctrace=1` 显示垃圾回收日志，`inittrace=1` 跟踪包初始化耗时。
12. `GCCGO` 使用 `gccgo` 编译器时的路径（默认使用官方 Go 编译器）。

**（4）其他常用参数**
13. `GOTMPDIR` 临时文件目录，编译时生成的中间文件存放位置。
14. `GOEXE` 可执行文件后缀（Windows 为 `.exe`，其他系统为空）。
15. `GOFLAGS` 传递给 Go 工具的默认参数（如 `-mod=readonly`）。
16. `GOVERSION` 当前 Go 版本（如 `go1.21.0`）。

**示例用法**：
```shell
# 查看所有环境变量
go env

# 查看单个变量
go env GOPATH

# 修改配置
go env -w GOPROXY=https://goproxy.cn,direct
```
17. go run
go run 命令可以编译并运行命令源码文件。
go run 可以接受多个 `.go` 文件作为参数，但通常推荐将代码组织到一个包中，并使用 `main` 包。
go run 会生成临时的可执行文件，并在运行结束后删除。
`-ldflags` 是 Go 语言中用于传递给链接器的选项参数。它通常与 `go build` 或 `go run` 命令一起使用，用于控制链接过程中的行为。

以下是一些常见的 `-ldflags` 参数及其作用：
18. `-X importpath.name=value`
19. 用于在编译时设置包变量的值。这在需要动态注入配置或版本信息时非常有用。例如：
```bash
go run -ldflags "-X 'main.version=1.0.0'" main.go
```
这会将 `main` 包中的 `version` 变量设置为 `1.0.0`。
20. `-w`
21. 禁用 DWARF 调试信息的生成。这可以减小生成的可执行文件的大小。
22. 示例：
```bash
go run -ldflags "-w" main.go
```
23. `-s`
24. 禁用符号表的生成。与 `-w` 一起使用时，可以显著减小可执行文件的大小。
25. 示例：
```bash
go run -ldflags "-s -w" main.go
```
26. `-H windowsgui` (Windows 特定)
27. 在 Windows 平台上，用于生成一个没有控制台窗口的 GUI 应用程序。
28. 示例：
```bash
go run -ldflags "-H windowsgui" main.go
```
29. `-linkshared`

30. 启用共享库链接。这在使用共享库（如 CGO）时可能需要。
31. 示例：
```bash
go run -ldflags "-linkshared" main.go
```
32. `-extld <linker>`

33. 指定外部链接器。默认情况下，Go 使用 `clang` 或 `gcc` 作为链接器。
34. 示例：
```bash
go run -ldflags "-extld gcc" main.go
```
35. `-buildid <id>`

36. 设置构建 ID。构建 ID 是一个唯一标识符，用于区分不同的构建。
37. 示例：
```bash
go run -ldflags "-buildid mybuildid" main.go
```
38. `-importcfg <file>`

39. 从文件中读取导入配置。这在处理复杂的依赖关系时可能有用。
40. 示例：
```bash
go run -ldflags "-importcfg imports.txt" main.go
```
41. `-work`

42. 保留编译过程中生成的临时文件。这可以帮助调试和分析编译过程。
43. 示例：
```bash
go run -ldflags "-work" main.go
```
44. `-n`

45. 显示链接器的命令，但不实际执行链接。这可以帮助调试链接器的调用过程。
46. 示例：
```bash
go run -ldflags "-n" main.go
```
47. `-x`

48. 显示链接器的命令并执行链接。这可以帮助调试链接器的调用过程，同时生成可执行文件。
49. 示例：
```bash
go run -ldflags "-x" main.go
```
这些参数可以根据具体需求进行组合使用。例如，如果你想要减小生成文件的大小并禁用调试信息，可以使用：
```bash
go run -ldflags "-s -w" main.go
```
如果你有更多具体需求或问题，欢迎随时提问！

go get

`go get`可以根据要求和实际情况从互联网上下载或更新指定的代码包及其依赖包，并对它们进行编译和安装。

go build

`go build` 是 Go 语言中的一个基础命令，用于将 Go 源代码编译生成可执行文件或包文件（源码中的 `.go` 文件）。它类似于其他编程语言中的编译工具（如 C++ 中的 `gcc`），但它的简洁性让它在开发流程中非常方便。

`go build` 是 Go 开发的基本工具之一。它的主要作用是将一个或多个 `.go` 文件编译成一个可执行文件（`exe` 文件）或者生成一个包文件（`.a` 文件）。我们可以将其理解为一个“编译厨师”，它会“烹饪”（编译）代码，并为我们生成 “成品”（可执行文件或包文件）。
### 基本用法
`go build` 命令的基本语法如下：
```bash
go build
```
1. 编译并生成可执行文件

假设你有一个简单的 Go 程序：
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```
直接运行：
```bash
go build
```
这会自动生成一个名为 `main`（或文件名的其他部分，取决于文件名）的可执行文件。如果当前目录中有多个文件，它会将它们视为一个模块并进行编译。

2. 编译并生成包文件（`.a`）
如果当前目录中的文件属于一个非 `main` 包的文件，那么运行 `go build` 会生成一个包文件（`.a`）。

例如，如果你有一个名为 `mymath` 的包：
```go
package mymath

func Add(a, b int) int {
    return a + b
}
```
运行 `go build` 会生成一个 `mymath.a` 文件。
3. 指定输出文件名
```bash
go build -o myprogram
```
这会将生成的可执行文件命名为 `myprogram`。
4. 与 `go run` 的区别
5. `go run` 会编译并立即运行程序。
6. `go build` 只编译程序，不会运行。它生成可执行文件或包文件供后续使用。
### 参数介绍
`go build` 命令可以接受许多参数，以控制编译过程。以下是一些常用的参数：
`-o [filename]`
指定生成的可执行文件或包文件的名称。例如：
```bash
go build -o myapp
```
生成的文件名为 `myapp`。
`-v`
显示编译过程中处理的包名称。例如：
```bash
go build -v
```
输出类似于：
```plain
github.com/example/project
```
`-a`
强制重新构建所有包，即使包没有发生变化。例如：
```bash
go build -a
```
`-i`
在编译后安装依赖包。这在某些项目结构中很有用。例如：
```bash
go build -i
```
`-ldflags`
传递给链接器的参数。可以用于设置版本信息、去除符号表等。例如：
```bash
go build -ldflags "-s -w"
```
1. `-s`：移除符号表。
2. `-w`：移除调试信息。
`-gcflags`
传递给 Go 编译器的参数。例如：
```bash
go build -gcflags "all=-N -l"
```
3. `-N`：禁用优化。
4. `-l`：禁用内联。
### 工作原理
当运行 `go build` 时，它会执行以下操作：

1. **解析源代码**：查找当前目录下的所有 `.go` 文件，并分析它们的依赖关系。
2. **编译源代码**：将源代码转换为中间表示（IR）形式，然后生成目标代码。
3. **链接**：将生成的目标代码与依赖的库文件链接在一起，生成最终的可执行文件或包文件。

示例

示例 1：编译并生成可执行文件
假设你有一个名为 `main.go` 的文件，内容如下：
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```
运行：
```bash
go build
```
这会在当前目录下生成一个名为 `main`（Windows 上是 `main.exe`）的可执行文件。

示例 2：指定输出文件名
```bash
go build -o hello
```
生成的可执行文件名是 `hello`。

示例 3：编译并查看编译过程
```bash
go build -v
```
输出：
```plain
github.com/user/project
```

示例 4：指定编译和链接参数
```bash
go build -gcflags="all=-trimpath" -ldflags="-s -w"
```
这会禁用路径修剪和去符号表/调试信息。

go install

`go install`用于编译并安装指定的代码包及它们的依赖包。

go clean

`go clean` 是用于清理项目的命令，主要用来删除编译过程中生成的一些临时文件。以下是一些常见的用法：
### 基本用法
```bash
go clean [flags] [packages]
```
### 常见参数
1. `-i`：删除下载的包。
2. `-n`：显示要删除哪些文件，但不实际执行清理。
3. `-r`：递归清理依赖的包。
4. `-x`：显示执行的每一步清理操作。
### 示例
1. **清理当前目录下的编译生成文件**：
```bash
go clean
```
这会删除当前目录下的编译生成文件，如 `.exe` 文件、`main` 文件等。

2. **清理所有生成文件，包括下载的包**：
```bash
go clean -i
```
### 注意事项
1. `go clean` 不会删除源代码文件和版本控制相关的文件。
2. 如果项目中有自定义编译规则生成的文件，需要手动清理。

# 编译器
Go 编译器需要在`go tool`的帮助下执行。
1. compile Go 编译器（将 `.go` 代码编译为 `.o` 对象文件）
```go
go tool compile -o output.o input.go

// -I <dir>：指定依赖包的路径
go tool compile -I "$GOROOT/pkg/windows_amd64" main.go

// -S：输出汇编代码
go tool compile -S main.go

// -N：禁用优化（方便调试）
go tool compile -N main.go
```
2. link 将对象文件（`.o`）链接为可执行文件。
```go
go tool link -o output.exe input.o

// -L <dir>：指定库文件的搜索路径
go tool link -L "$GOROOT/pkg/windows_amd64" -o main.exe main.o
```
3. asm 编译汇编代码（`.s` 文件）为对象文件。
```go
go tool asm -o output.o input.s
```
4. pprof 分析程序的 CPU、内存性能问题。需先导入 `net/http/pprof` 包并启动 HTTP 服务。
```go
// 安装
go tool pprof http://localhost:6060/debug/pprof/heap

import _ "net/http/pprof"

func main() {
    go func() {
        log.Println(http.ListenAndServe("localhost:6060", nil))
    }()
    // ...其他代码
}
```
5. objdump 查看二进制文件或对象文件的汇编代码。
```go
// -s <symbol>：指定要反汇编的函数名（如 main.main）
go tool objdump -s main.main main.exe
```
6. trace 分析程序执行期间的 Goroutine 调度、系统调用等事件。
```go
// 在代码中生成跟踪文件
f, _ := os.Create("trace.out")
trace.Start(f)
defer trace.Stop()

// 运行
go tool trace trace.out
```
7. go cover
```shell
// todo
```

# 数据结构
## **Array**
1. 数组基础

go 语言的数组是值语义，并不像是 C 语言那样指数组的第一个元素的指针，而是表示一个完整的值。 当一个数值变量被赋值或者被传递的时候，会复制整个数组，开销很大，因此经常使用一个指向数组的指针，但是数组指针并不是数组。 使用`len()`计算数组的长度；用`cap()`计算数组的容量。在数组中，二者相等。

2. 一维数组
```go
package main

import "fmt"

func main(){
  var array1 = [5]int{1,2,3,4,5}
  fmt.Println(array1)

  // 这是一种语法糖，让编译器自己去数有多少个数，懒啊
  var array2 = [...]int{1,2,3,4,5,6}
  fmt.Println(array2)
}
```
3. 二维数组
```go
package main

import "fmt"

func main(){
  var array1 = [][]int{{1,2,3,4},{1,2,3,4},{1,2,3,4},{1,2,3,4}}
  for i:=0;i<len(array1);i++{
    for j:=range 4{
      fmt.Print(array1[i][j]," ")
    }
    
    fmt.Print("\n")
  }
}
```
4. 数组的特点
    • 数组是定长的；
    • 数组是值类型，赋值或者作为参数都是值拷贝；
    • 数组的长度是数组类型的组成部分；
    • 可以根据数组创建切片。
5. 数组遍历方式
```go
var array=[...]int{1,2,3,4,5,6,7}

//方式1
for i:=range array{
    fmt.Printf("%d",array[i])
}

//方式2
for index,value:=range array{
    fmt.Printf("%d",index)
    fmt.Printf("%d",value)
}

//方式3
for i:=0;i<len(array);i++{
    fmt.Printf("%d",array[i])
}
```
使用`for...range`方式遍历数组可以保证数组不会越界，但是这样的遍历方式是复制后遍历，复制的过程会加大消耗，效率会低一点。

6. 数组的比较

数组支持`==`、`!=`操作符，因为内存总是被初始化过的，`前提是长度相等`。

7. 注意
    • 长度为 0 的数组（空数组）在内存中并不占用空间；
    • go 语言中数组的传递方式是值传递，为了节约性能请使用引用传递。
## Slice
1. slice 基础

slice 就是一个动态数组。底层数组是可以被多个 slice 同时指向的，因此对一个 slice 的元素进行操作是有可能影响到其他 slice 的。

slice 是一个动态数组，它包含三个部分：指向底层数组的指针、长度（len）和容量（cap）。len 表示当前 slice 中有效元素的数量，而 cap 表示底层数组能够容纳的最大元素数量。
```go
// 直接声明
var slice1 []int

slice1=append(slice1,1)

// new，slice2 是个指针
slice2:=new([]int)

// 字面量
slice3:=[]int{1,2,3,4,5}

// make, len=5, cap=10
slice4:=make([]int,5,10)

// 当然还可以从 array 和其他 slice 中截取
```
2. slice 的比较

⚠️注意“空切片”和“切片为空”的区别。
```go
// nil slice 和 nil 相等，一般用来表示一个不存在的切片
var s1 []int

if s1==nil{
    fmt.Println("Yes")//相等
}

// slice 为空和 nil 不相等，一般用来表示一个空的集合
s1:=[]int{}
if !reflect.DeepEqual(s1,nil){
    fmt.Println("No")//不相等
}
```
3. slice 扩容
    • go1.18 版本之前：当容量小于等于 1024 时，2 倍扩容；当容量大于 1024 时，1.25 倍扩容；
    • go1.18 版本之后：小于 256 时，2 倍扩容；大于 256 时，`newcap += (newcap + 3 * 256) / 4`
4. slice 拷贝

拷贝前后两个变量共享底层数组，对一个切片的修改会影响另一个切片的内容。 使用`copy()`内置函数拷贝两个切片时，会将原切片的数据逐个拷贝到目的切片指向的数组，拷贝数组取两个切片长度的最小值。

5. slice 排序

可以使用内置函数`sort()`。
```go
package main

import "fmt"

func myAppend(s[]int)[]int{
    //这里s结构体虽然改变了，但并不会改变外层函数的s结构体
    fmt.Println("参数s:",s,&s[0])
    s=append(s,100)
    fmt.Println("修改后的s:",s,&s[0])
    //这两个s的地址已经不一样了
    return s
}

func myAppendPtr(s*[]int){
    //会改变外层s结构体本身
    *s=append(*s,100)
}

func main(){
    s:=[]int{1,1,1}
    newS:=myAppend(s)
    fmt.Println("s:",s)
    fmt.Println("newS:",newS)
    s=newS
    myAppendPtr(&s)
    fmt.Println("s:",s)
}
```
6. slice 作为函数参数
```go
package main

import "fmt"

func modifySlice(s []int) {
    s[0] = 99 // 修改 slice 的第一个元素
}

func main() {
    slice := []int{1, 2, 3}
    modifySlice(slice)
    fmt.Println(slice) // 输出: [99 2 3]
}
```
```go
package main

import "fmt"

func reassignSlice(s []int) {
    s = []int{4, 5, 6} // 重新赋值
}

func main() {
    slice := []int{1, 2, 3}
    reassignSlice(slice)
    fmt.Println(slice) // 输出: [1 2 3]
}
```
slice 作为函数参数传递的是指针头。

7. slice 并发

⚠️ 踩过坑！！

切片不是协程安全的，在使用切片的时候需要配合锁使用。

8. slice 比较

slice 直接用 `==` 和 `!=` 比较的是比较的 slice 指针的头，仅仅包含指针、len 和 cap，并不包含里面的元素；

可以自己遍历或者使用 reflect 的 deepEqual 方法，其方式是递归，性能不太好，如果想快点，可以用挨个自己比较。

9. slices 包

`slices` 包是 Go 1.21 版本中引入的一个切片泛型库，提供了许多用于处理切片（slice）的有用函数。
```go
package main

import (
  "fmt"
  "slices"
)

func main() {
  names := []string{"Alice", "Bob", "Vera"}
  // 二分搜索
  index, ok := slices.BinarySearch(names, "Vera")
  fmt.Printf("index: %d\t Status: %t\n", index, ok)

  // 裁剪：删除切片中未使用的容量，返回一个长度和容量相同的新切片
  names = append(names, "Tony")
  fmt.Printf("names len: %d\t cap: %d\n", len(names), cap(names))
  names2 := slices.Clip(names)
  fmt.Printf("after clip len: %d\t cap: %d\n", len(names2), cap(names2))

  // 克隆：返回切片的去浅拷贝副本
  names3 := slices.Clone(names2)
  fmt.Printf("names2 address: %#v\tnames3 address: %#v\n", &names2[0], &names3[0])

  // 压缩：将切片中连续的相同元素替换为一个元素
  intList := []int{1, 2, 3, 3, 4, 5, 6}
  afterCompactIntList := slices.Compact(intList)
  fmt.Printf("after compact: %#v\n", afterCompactIntList)

  // 比较：比较两个切片的大小
  c1 := []string{"Alice", "Bob", "Vera"}
  c2 := []string{"Alice", "Bob", "Xena"}
  cRes := slices.Compare(c1, c2)
  fmt.Printf("compare result: %d\n", cRes)

  // 包含：判断切片是否包含指定元素
  c3 := []string{"Alice", "Bob", "Vera"}
  containRes := slices.Contains(c3, "Alice")
  fmt.Printf("contain result: %t\n", containRes)

  // 删除：从切片中删除指定范围的元素，区间 [1,2)
  c4 := []string{"Alice", "Bob", "Vera"}
  deleteRes := slices.Delete(c4, 1, 2)
  fmt.Printf("delete result: %#v\n", deleteRes)

  // 相等：判断两个切片是否相等
  c5 := []string{"Alice", "Bob", "Vera"}
  c6 := []string{"Alice", "Bob", "Vera"}
  equalRes := slices.Equal(c5, c6)
  fmt.Printf("equal result: %t\n", equalRes)

  // 扩容：增加切片的容量
  c7 := []string{"Alice", "Bob", "Vera"}
  growRes := slices.Grow(c7, 10)
  fmt.Printf("before cap: %d, after cap: %d\n", cap(c7), cap(growRes))

  // 索引：查找元素在切片中的索引
  indexRes := slices.Index(c7, "Alice")
  fmt.Printf("index result: %#v\n", indexRes)

  // 插入：向切片中插入元素
  insertRes := slices.Insert(c7, 1, "A", "B")
  fmt.Printf("insert result: %#v\n", insertRes)

  // 是否排序：判断切片是否已排序
  sortedRes := slices.IsSorted(c7)
  fmt.Printf("sorted result: %#v\n", sortedRes)

  // 最大值：查找切片中的最大元素
  maxRes := slices.Max(c7)
  fmt.Printf("max result: %#v\n", maxRes)

  // 最小值：查找切片中的最小元素
  minRes := slices.Min(c7)
  fmt.Printf("min result: %#v\n", minRes)

  // 替换：替换切片中的元素
  repRes := slices.Replace(c7, 1, 2, "OOO")
  fmt.Printf("replace result: %#v\n", repRes)

  // 反转：反转切片中的元素
  slices.Reverse(c7)
  fmt.Printf("reverse result: %#v\n", c7)

  // 所有：返回一个map迭代器
  allRes := slices.All(c7)
  for key, value := range allRes {
    fmt.Printf("key: %d\tvalue:%s\n", key, value)
  }

  // Backward返回一个遍历切片中索引值对的迭代器，以降序向下遍历切片。
  slices.Backward()

  /*
    Chunk返回一个遍历连续子片的迭代器，子片最多包含s的n个元素。
    除最后一个子片外，所有子片的大小都为n。
    所有子片都被裁剪为没有超过长度的容量。
    如果s为空，则序列为空：序列中没有空片。如果n小于1，块会产生panic。
  */
  slices.Chunk()

  // Collect将seq中的值收集到一个新的切片中并返回它。
  slices.Collect()

  // Concat返回一个新的切片，将传入的切片连接起来。
  slices.Concat()

  /*
    Repeat返回一个新切片，该切片重复给定次数的提供的切片。
    结果具有长度和容量（len(x) * count）。结果永远不会是nil。
    如果count为负或（len(x) * count）的结果溢出，则重复panic。
  */
  slices.Repeat()
}
```
## Map
1. map 基础

map 是 go 语言提供的 **key-value** 形式的无序集合，键值对的键有唯一性要求，map 的底层是一个哈希表（并不是简单的 hash table，还涉及桶等结构）。
```go
// 使用map创建一个map
mp:=make(map[string]int)

//向map中添加值
mp["user:1"]=10
mp["user:2"]=11

//删除map
delete(mp,"user:2")

//定义nil map，这个map不能加数据了
var mp map[string]int
if mp==nil{
    fmt.Println("Yes")
}

// 定义空 map
var mp2=map[string]int{}
mp2["user:4"]=1

// 判断 map 中有没有这个字段，使用 common ok 语法
mp:=make(map[string]int)
mp["age"]=11
mp["haha"]=2
if _, exist := mp["age"]; exist {
    fmt.Println("exist")
}else{
    fmt.Println("not exist")
}
```
2. map 在元素赋值之前必须初始化，要么用`make`函数，要么声明时就初始化；
3. map 的遍历顺序不是固定的，如果需要排序，可以对 map 的 key 进行排序。go 使用链地址法来解决 hash 冲突；
4. map 是线程不安全的。map 在扩缩容时，需要停止数据迁移，迁移的过程并没有采用锁机制避免并发操作，而是会对某个标识位标志为 1，表示此时正在迁移数据。假如有其他 goroutine 对 map 也停止写操作，当它检测到标识位为 1 时，将会直接 panic。假如我们想要并发平安的 map，则需要运用`sync.map`；
5. map 对 value 的类型没有限制，但是对 key 的类型有严格要求：key 的类型应该严格定义了作为“`==`”和“`!=`”两个操作符的操作数时的⾏为，因此函数、map、切⽚不能作为 map 的 key 类型。

6. map 实现原理

map 的设计也被称为 “The dictionary problem”，它的任务是设计一种数据结构用来维护一个集合的数据，并且可以同时对集合进行增删查改的操作。最主要的数据结构有两种：`哈希查找表（Hash table）`、`搜索树（Search tree）`。

哈希查找表用一个哈希函数将 key 分配到不同的桶（bucket，也就是数组的不同 index）。这样，开销主要在哈希函数的计算以及数组的常数访问时间。在很多场景下，哈希查找表的性能很高。

哈希查找表一般会存在“碰撞”的问题，就是说不同的 key 被哈希到了同一个 bucket。一般有两种应对方法：`链表法`和`开放地址法`。`链表法`将一个 bucket 实现成一个链表，落在同一个 bucket 中的 key 都会插入这个链表。`开放地址法`则是碰撞发生后，通过一定的规律，在数组的后面挑选“空位”，用来放置新的 key。

搜索树法一般采用自平衡搜索树，包括：AVL 树，红黑树。

自平衡搜索树法的最差搜索效率是 O(logN)，而哈希查找表最差是 O(N)。当然，哈希查找表的平均查找效率是 O(1)，如果哈希函数设计的很好，最坏的情况基本不会出现。还有一点，遍历自平衡搜索树，返回的 key 序列，一般会按照从小到大的顺序；而哈希查找表则是乱序的。

7. map 扩容

这是个复杂的过程，这里就不再写了。

8. map 排序
```go
func main(){
    rand.Seed(time.Now().UnixNano())//初始化随机数种子
    var scoreMap=make(map[string]int,200)
    for i:=0;i<100;i++{
        key:=fmt.Sprintf("stu%02d",i)//生成stu开头的字符串
        value:=rand.Intn(100)//生成0~99的随机整数
        scoreMap[key]=value
    }
    //取出map中的所有key存入切片keys
    var keys=make([]string,0,200)
    for key:=range scoreMap{
        keys=append(keys,key)
    }
    //对切片进行排序
    sort.Strings(keys)//按照排序后的key遍历map
    for _,key:=range keys{
        fmt.Println(key,scoreMap[key])
    }
}
```
9. maps 包
```go
package main

import (
  "maps"
)

func main() {
  mp := map[string]int{
    "Tom":   19,
    "Jerry": 80,
    "Alice": 30,
  }

  /*
    All返回一个遍历m的键值对的迭代器。
    迭代顺序没有指定，也不保证每次调用都是相同的。
  */
  maps.All(mp)

  /*
    Clone返回一个m的副本。这是一个浅克隆：使用普通赋值设置新的键和值。
  */
  maps.Clone()

  /*
    Collect将seq中的键值对收集到一个新的映射中并返回它。
  */
  maps.Collect()

  /*
    Copy复制src中的所有键/值对，并将它们添加到dst。
    当src中的键已经在dst中存在时，dst中的值将被src中与该键关联的值覆盖。
  */
  maps.Copy()

  /*
    Equal报告两个映射是否包含相同的键/值对。使用==比较值。
  */
  maps.Equal()

  /*
    Insert将seq中的键值对添加到m中。
    如果seq中的键在m中已经存在，则其值将被覆盖。
  */
  maps.Insert()

  /*
    Keys返回一个遍历m中的键的迭代器。
    迭代顺序没有指定，也不保证每次调用都是相同的。
  */
  maps.Keys()

  /*
    Values在m中的值上返回一个迭代器。
    迭代顺序没有指定，也不保证每次调用都是相同的。
  */
  maps.Values()
}
```
10. map 并发

map 本身不是线程安全的，因此需要使用 sync 包里的 Map。
```go
package main

import (
  "sync"
)

func main() {
  mp := sync.Map{}

  /*
    Clear删除所有条目，导致空Map。
  */
  mp.Clear()

  /*
    如果key的值等于old，则CompareAndDelete删除该条目。旧值必须具有可比较的类型。
    如果map中没有key的当前值，CompareAndDelete返回false（即使旧值是nil接口值）。
  */
  mp.CompareAndDelete()

  /*
    如果映射中存储的值等于旧值，则CompareAndSwap交换key的旧值和新值。
    旧值必须具有可比较的类型。
  */
  mp.CompareAndSwap()

  /*
    Delete删除键的值。
  */
  mp.Delete()

  /*
    Load为键返回存储在映射中的值，如果没有值则返回nil。
    ok结果表明是否在映射中找到了值。
  */
  mp.Load()

  /*
    LoadAndDelete删除键的值，如果有，则返回先前的值。
    加载的结果报告键是否存在。
  */
  mp.LoadAndDelete()

  /*
    LoadOrStore返回键的现有值（如果存在）。否则，它存储并返回给定的值。
    如果值已加载，则加载结果为true，如果已存储，则加载结果为false。
  */
  mp.LoadOrStore()

  /*
    Range对映射中的每个键和值依次调用f。如果f返回false， range停止迭代。
    Range不一定对应于Map内容的任何一致快照：任何键都不会被访问超过一次，但是如果任何键的值被并发地存储或删除（包括通过f）， Range可能反映在Range调用期间从任何点对该键的任何映射。
    Range不会阻塞接收器上的其他方法；甚至f本身也可以调用m上的任何方法。
    Range可以是O(N)，包含映射中的元素数量，即使f在调用一定次数后返回false。
  */
  mp.Range()

  /*
    Load为键返回存储在映射中的值，如果没有值则返回nil。
    ok结果表明是否在映射中找到了值。
  */
  mp.Load()

  /*
    Store设置键的值。
  */
  mp.Store()

  /*
    Swap将值交换为一个键，如果有，则返回前一个值。
    加载的结果报告键是否存在。
  */
  mp.Swap()
}
```
## String
1. string 基础

string 是不可改变的字节序列，类似于一个定长的数组。使用 rune 看上去可以改变 string 的值，实质上只是拷贝版。

2. string 拼接
    • 使用`+`直接拼接
```go
"hello"+",world"
```
3. `fmt.Sprintf()`
```go
str:="asong"
str=fmt.Sprintf("%s%s",str,str)
```
4. `Strings.builder`
```go
var builder strings.Builder
builder.WriteString("asong")
builder.String()
```
5. `bytes.Buffer`
```go
buf:=new(bytes.Buffer)
buf.WriteString("asong")
buf.String()
```
6. `strings.join`
```go
baseSlice:=[]string{"asong","真帅"}
strings.Join(baseSlice,"")
```
7. slice `append`
```go
buf:=make([]byte,0)
base="asong"
buf=append(buf,base...)
string(base)
```
8. 效率比较：`strings.Join` ≈ `strings.Builder` > `bytes.Buffer` > `+` > `fmt.Sprintf`

9. string 类型转换
    • string 与 byte 的转换
```go
var str = "Hello World"
var str_bytes = []byte(str)

fmt.Printf("源字符串：%s\n",str)
fmt.Printf("字符串数组：%s\n",str_bytes)

var str_address = &str
var str_bytes_address = &str_bytes[0]

fmt.Printf("源字符串地址：%d\n",str_address)
fmt.Printf("字符串数组地址：%d",str_bytes_address)
```
10. 使用内置的 `strconv 包`

11. strings 包
## Struct
1. struct 基础

struct 就是 go 的结构体。

2. 定义
```go
type Node struct{
    Id   uint
    Name string
    Age  uint
}
```
3. 初始化
```go
// 进行了初始化，即创建了一个 Node 类型的实例并赋予零值。
var node1 = Node{}

// 只是进行了声明，没有进行初始化，但同样会分配内存并赋予零值。
var node2 Node

// 此时 node1 与 node2 相等
```
4. struct 嵌套
```go
package main

import "fmt"

type Page struct {
  PageIndex uint
  PageSize  uint
  Total     uint
}

type Stu struct {
  Page
  ID   uint
  Name string
}

type Stu2 struct {
  Page Page
  ID   uint
  Name string
}

func main() {
  var stu = Stu{
    Page: Page{PageIndex: 1, PageSize: 10, Total: 10},
    ID:   1,
    Name: "test name 1",
  }
  fmt.Printf("%#v\n", stu)

  var stu2 = Stu2{
    Page: Page{PageIndex: 1, PageSize: 10, Total: 10},
    ID:   2,
    Name: "test name 2",
  }
  fmt.Printf("%#v\n", stu2)
}
```
似乎，不论使用具名还是匿名，在初始化的时候都要带上原来的结构。

5. 匿名 struct
```go
package main

import "fmt"

func main() {
  var node1 struct {
    ID   uint
    Name string
  }
  node1.ID = 1
  node1.Name = "name"

  fmt.Printf("%#v\n", node1)
}
```
---

6. struct 比较

⚠️struct 比较的前提是里面不能存在 slice、map 和 function。

7. 相同原型的 struct
    • 实例值不一样：不相等
    • 实例值一样：相等（和顺序无关）
8. 不同原型的 struct，不能使用`==`直接比较，需要使用`reflect.DeepEqual(any,any)`，
## channel

channel 是 Go 的并发原语，用于在 goroutine 之间传递数据（**不要通过共享内存来通信，要通过通信来共享内存**）。
1. 创建：`ch := make(chan int)`（无缓冲）/ `make(chan int, 3)`（缓冲 3）。
2. 发送/接收：`ch <- v` / `v := <-ch`。
3. 关闭：`close(ch)`；从已关闭的 channel 接收会拿到零值，`v, ok := <-ch` 中 `ok=false` 表示已关闭且无数据。
4. 无缓冲 channel 的发送会阻塞直到有接收者（同步）；缓冲 channel 在满/空时阻塞。
5. `select` 可同时等待多个 channel，配合 `default` 非阻塞、`time.After` 实现超时。
## 迭代器
Go 1.23 引入标准库 `iter` 包，统一了迭代器协议：
1. `iter.Seq[V]`：单值迭代器（如遍历切片元素）；
2. `iter.Seq2[K, V]`：键值对迭代器（如遍历 map）；
3. `iter.Pull`：把推送式（push）迭代器转为拉取式（pull），返回 `(next, stop)` 函数；
4. `range` 直接支持 `for v := range seq {}` 或 `for k, v := range seq2 {}`。
```go
// 自定义一个整数序列迭代器
func countTo(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := 1; i <= n; i++ {
			if !yield(i) { // yield 返回 false 时停止迭代
				return
			}
		}
	}
}
func main() {
	for v := range countTo(3) {
		fmt.Println(v) // 1 2 3
	}
}
```

# 函数
## 闭包
闭包是捕获了外部变量的函数。Go 中函数是一等公民，可作为返回值，从而“记住”定义时的环境。
```go
func counter() func() int {
	n := 0
	return func() int { // 闭包捕获了 n
		n++
		return n
	}
}
func main() {
	c := counter()
	fmt.Println(c(), c()) // 1 2
}
```
注意：在 `for` 循环里启动 goroutine 并引用循环变量时，Go 1.22 之前会因变量复用导致都拿到最后一个值，需用局部副本或 Go 1.22+ 的新语义（每次迭代独立变量）。

# 接口
接口是一组方法签名的集合，实现接口只需实现其全部方法（隐式实现，无需 `implements`）。
1. 空接口 `interface{}`（Go 1.18+ 写作 `any`）可接收任意类型。
2. 类型断言：`v, ok := x.(T)`，失败时 `ok=false` 不 panic。
3. 类型选择：`switch v := x.(type) { case int: ... case string: ... }`。
4. 接口组合：`type ReadWriter interface { Reader; Writer }`。
5. ⚠️ 坑：只有值为 `nil` 且类型也为 `nil` 的接口才等于 `nil`；把一个 `nil` 具体指针赋给接口后，接口本身非 `nil`。
```go
type Animal interface{ Speak() string }
type Dog struct{}
func (d Dog) Speak() string { return "Woof" } // 隐式实现 Animal
func main() {
	var a Animal = Dog{}
	fmt.Println(a.Speak()) // Woof
}
```

# 泛型
Go 语言的泛型（Generics）用于创建可重用的代码，无需为每种具体类型重复编写相同的逻辑。泛型在 Go 1.18 版本中正式引入，为开发者提供了编写更具通用性和灵活性的代码的能力。
### 泛型的基本概念
泛型允许在函数、类型声明和接口中使用类型参数，从而编写能够处理多种类型数据的通用代码。

例如，一个简单的泛型函数可以用来交换两个值的顺序，而无需知道具体的类型：
```go
func Swap[T any](a, b *T) {
    *a, *b = *b, *a
}
```
这里的 `[T any]` 表示 `T` 是一个类型参数，`any` 是一个约束类型，表示 `T` 可以是任意类型。
### 类型参数和类型约束
1. **类型参数**：定义泛型时使用的占位符，表示实际类型将在使用时指定。例如，`[T any]` 中的 `T` 是一个类型参数。
2. **类型约束**：限制类型参数可以使用的具体类型，通常通过接口定义。例如，`any` 是所有类型的集合，而更具体的约束可以通过自定义接口实现。
### 泛型函数
泛型函数可以根据传入类型的类型参数自动适应不同的类型。以下是一个泛型切片反转的函数示例：
```go
func Reverse[T any](s []T) {
    for i, j := 0, len(s)-1; i < j; i, j = i+1, j-1 {
        s[i], s[j] = s[j], s[i]
    }
}
```
在这个例子中，`Reverse` 函数可以接收任何类型的切片，并对其进行反转操作。
### 泛型类型
不仅可以定义泛型函数，还可以定义泛型类型。例如，可以创建一个泛型队列结构体：
```go
type Queue[T any] struct {
    elements []T
}

func (q *Queue[T]) Push(v T) {
    q.elements = append(q.elements, v)
}

func (q *Queue[T]) Pop() T {
    if len(q.elements) == 0 {
        var zero T
        return zero
    }
    v := q.elements[0]
    q.elements = q.elements[1:]
    return v
}
```
这个队列可以存储任何类型的元素，例如整数、字符串等。
### 泛型接口
通过泛型接口，可以创建能够处理不同类型数据的接口。以下是一个支持多种类型比较的泛型排序接口示例：
```go
type Order[T any] interface {
    Less(a, b T) bool
}

type StringAsc struct{}

func (sa StringAsc) Less(a, b string) bool {
    return a < b
}

type IntDesc struct{}

func (id IntDesc) Less(a, b int) bool {
    return a > b
}

func Sort[T any, O Order[T]](arr []T, order O) {
    sort.Slice(arr, func(i, j int) bool {
        return order.Less(arr[i], arr[j])
    })
}
```
### 泛型的实际应用
### 1 数据结构
1. **泛型切片**：可以通过泛型定义一个能够存储任意类型切片的函数或结构体。
2. **泛型映射**：使用泛型可以创建能够处理多种键和值类型的映射。
### 2 算法
1. **排序算法**：如上文中的排序示例，可以使用泛型编写通用的排序算法。
2. **通用计算函数**：例如，求数组元素和的泛型函数：
```go
func Sum[T ~int | ~float64](s []T) T {
    var sum T
    for _, v := range s {
        sum += v
    }
    return sum
}
```
这里的 `~int | ~float64` 表示 `T` 必须是基础类型 `int` 或 `float64`。
### 3 错误处理
1. 泛型可以用于创建能够支持多种错误类型的错误处理机制。
### 泛型的限制（Go 1.27）
1. **类型推断仍有限**：Go 1.27 把函数类型推断扩展到赋值、复合字面量、类型转换和 channel 发送，但复杂嵌套场景仍可能需要显式写出类型实参。
2. **没有泛型常量**：常量不能是类型参数；`const N T` 不合法。
3. **类型参数不是具体类型**：不能直接访问字段、调用方法（除非约束里有该方法）、做类型断言，也不能用 `T` 直接做复合字面量。
4. **泛型方法在 Go 1.27 才支持**：之前只能用泛型函数或泛型类型；升级老代码时注意最低版本。
5. **约束要写清底层类型**：`~int` 表示「底层类型是 int 的任意命名类型」，只写 `int` 不包含自定义类型。
6. **不要过度泛型化**：只有一个实现、或行为差异大时，接口/具体类型更清晰；泛型适合「容器、算法、通用工具」。
### 总结
Go 泛型的引入为编写通用、可重用的代码提供了强大的工具。通过类型参数和类型约束，可以为不同类型的数据编写统一的逻辑，提高代码的灵活性和可维护性。掌握泛型的使用对于现代 Go 程序员来说至关重要。

# 错误处理
1. 不可恢复故障
```go
panic("some bad things happened.")

defer func(){
    if err := recover(); err != nil {
        // do something
    }
}()
```
如果不处理的话，程序就会自动退出，并打印出错误信息以及错误堆栈。

2. 可恢复故障
```go
import "errors"

err := errors.New("some error happened.")
```
3. 包装与判断

```go
// 包装：%w 保留错误链，调用方可用 errors.Is/As 判断
if err := repo.Save(user); err != nil {
    return fmt.Errorf("保存用户失败: %w", err)
}

// 判断哨兵错误
if errors.Is(err, sql.ErrNoRows) { ... }

// 提取自定义错误（注意：target 必须是指向错误类型的指针）
var sysErr *SysError
if errors.As(err, &sysErr) {
    c.Failure(ctx, sysErr.Code, sysErr.Msg)
}
```

> 自定义错误通常实现 `Error() string`，需要携带错误码时再加字段；
> 不要用字符串比较判断错误类型，用 `errors.Is` / `errors.As`。

# 反射
反射允许在运行时检查类型和值，核心在 `reflect` 包：
1. `reflect.TypeOf(x)` 返回类型信息（`reflect.Type`）；
2. `reflect.ValueOf(x)` 返回值信息（`reflect.Value`），`v.Interface()` 可还原为 `interface{}`；
3. `v.Kind()` 返回底层基础类型（如 `Int`/`Struct`/`Ptr`）；
4. 修改值需传指针且元素可寻址：`reflect.ValueOf(&x).Elem().SetInt(10)`；私有字段需配合 `unsafe` 才能改。
5. ⚠️ 反射有性能开销，且绕过编译期类型检查，非必要不滥用。

# 协程
## 线程和协程
1. 进程：资源分配的基本单位，独立地址空间，切换开销大（需切换内存空间），通信需通过 IPC（如管道、共享内存）；
2. 线程：CPU 调度的基本单位，共享同一进程的地址空间，切换开销小（共享内存），可直接读写共享变量；
3. 协程：用户级别的线程；
## 协程原理
Goroutine 是 Go 运行时管理的轻量级线程，初始栈仅 2KB，按需增长；创建代价远低于 OS 线程（用 `go func()` 即可启动）。
## 协程调度
Go 采用 **GMP 模型**：
1. `G`（Goroutine）：待执行的协程；
2. `M`（Machine）：操作系统线程；
3. `P`（Processor）：逻辑处理器，持有可运行 G 的本地队列，数量由 `GOMAXPROCS` 决定。
调度在用户态进行，配合**工作窃取**（work-stealing）平衡各 P 的负载，并在系统调用时把 M 与 P 解绑以避免阻塞整个 P。
## 协程通讯
Goroutine 间通过 **channel** 传递数据（见上文），或共享内存配合 **锁/原子操作**（见并发控制）。

# 并发控制
## 加锁
`sync` 提供了两种锁，分别是互斥锁 `sync.Mutex` 和读写锁 `sync.RWMutex`。
```plain
Lock 加锁
Unlock 解锁
```
```plain
Lock 加写锁
Unlock 释放写锁
RLock 加读锁
RUnlock 释放读锁
```
**性能比较**：

1. 读写比为 9:1 时，读写锁的性能约为互斥锁的 8 倍
2. 读写比为 1:9 时，读写锁性能相当
3. 读写比为 5:5 时，读写锁的性能约为互斥锁的 2 倍

**如何确保互斥锁的公平**

互斥锁有两种状态：正常状态和饥饿状态

。

在正常状态下，所有等待锁的 goroutine 按照 FIFO 顺序等待。唤醒的 goroutine 不会直接拥有锁，而是会和新请求锁的 goroutine 竞争锁的拥有。新请求锁的 goroutine 具有优势：它正在 CPU 上执行，而且可能有好几个，所以刚刚唤醒的 goroutine 有很大可能在锁竞争中失败。在这种情况下，这个被唤醒的 goroutine 会加入到等待队列的前面。 如果一个等待的 goroutine 超过 1ms 没有获取锁，那么它将会把锁转变为饥饿模式。

在饥饿模式下，锁的所有权将从 unlock 的 goroutine 直接交给交给等待队列中的第一个。新来的 goroutine 将不会尝试去获得锁，即使锁看起来是 unlock 状态, 也不会去尝试自旋操作，而是放在等待队列的尾部。

如果一个等待的 goroutine 获取了锁，并且满足一以下其中的任何一个条件：(1)它是队列中的最后一个；(2)它等待的时候小于 1ms。它会将锁的状态转换为正常状态。

正常状态有很好的性能表现，饥饿模式也是非常重要的，因为它能阻止尾部延迟的现象。
## 退出协程

Go 没有「杀死 goroutine」的 API，只能让它**自己退出**。常用三种方式：

```go
// 1. done channel
done := make(chan struct{})
go func() {
    for {
        select {
        case <-done:
            return
        default:
            // 干活
        }
    }
}()
close(done)

// 2. context（推荐，能带超时/取消原因）
ctx, cancel := context.WithCancel(context.Background())
go func() {
    for {
        select {
        case <-ctx.Done():
            return
        default:
            // 干活
        }
    }
}()
cancel()

// 3. 关闭输入 channel，range 自动结束
jobs := make(chan int)
go func() {
    for job := range jobs {   // channel 关闭后循环退出
        _ = job
    }
}()
close(jobs)
```

> 退出信号要能被「阻塞点」感知：`select`、`ctx.Done()`、带超时的 IO。
> 纯计算循环要定期检查 `ctx.Err()`，否则取消不了。

## 协程顺序

需要「等所有协程跑完」用 `sync.WaitGroup`；需要「按顺序执行」用 channel 或串行调用。

```go
var wg sync.WaitGroup
for i := 0; i < 3; i++ {
    wg.Add(1)
    go func(i int) {
        defer wg.Done()
        fmt.Println(i)
    }(i)
}
wg.Wait()

// Go 1.25+ 更简洁
var wg2 sync.WaitGroup
wg2.Go(func() { fmt.Println("task") })
wg2.Wait()
```

> 需要「任一失败就取消其余」用 `golang.org/x/sync/errgroup`，见补充篇。

# 内存管理
Go 的变量可能在栈或堆上分配：编译器通过**逃逸分析**（escape analysis）决定——若变量在函数返回后仍被引用，则逃逸到堆；否则留在栈（回收更快）。可用 `go build -gcflags="-m"` 查看逃逸结果。堆上内存由垃圾回收（见下）自动管理。

# 垃圾回收
go 语言的垃圾回收（GC）机制是一种自动内存管理机制，其主要目的是自动检测和回收不再使用的内存块，避免内存泄漏，使开发人员从手动内存管理中解脱出来。

**核心算法**
Go 语言的 GC 机制主要基于**标记-清除（Mark-and-Sweep）算法**和**三色标记（Tri-color Marking）算法**的改进版本。

**标记-清除算法**
标记-清除算法分为两个阶段：
1. 标记阶段：从根对象（如全局变量、栈上的局部变量等）开始，遍历所有可达的对象，并将它们标记为“可达”。
2. 清除阶段：遍历堆中的所有对象，回收那些未被标记为“可达”的对象。

**三色标记算法**
三色标记算法是标记-清除算法的一种改进，主要用于并发垃圾回收。它将对象分为三种颜色：
1. **白色**：未被标记的对象，表示不可达或尚未检查的对象。
2. **灰色**：已被标记但其引用的对象尚未被检查的对象。
3. **黑色**：已被标记且其引用的对象也已被检查的对象。
三色标记算法的工作流程如下：
4. **初始化**：所有对象都被标记为白色。
5. **标记阶段**：从根对象开始，遍历可达对象，将其颜色标记为灰色。
6. **灰色转黑色**：遍历灰色对象，将其引用的对象标记为灰色。
7. **完成标记**：将所有灰色对象标记为黑色。
8. **清除阶段**：回收所有白色对象。

**并发机制**
Go 语言的 GC 采用**并发标记和清除**的方式，以减少对程序执行的影响。
1. 并发标记：标记阶段主要部分是并发的，通过写屏障确保标记的正确性。
2. 并发清除：清除阶段可以是并发的或串行的，现代 Go 版本中通常采用并发清除。

**写屏障**
Go 的 GC 使用混合写屏障策略，在标记阶段与程序并发运行，同时保持标记的准确性和一致性。
1. 插入屏障：当一个对象的引用被修改为指向新对象时，插入屏障逻辑会确保新引用的对象被标记为灰色，避免漏标。
2. 删除屏障：当一个对象的引用被移除时，删除屏障逻辑会确保被移除的对象不会被错误回收。

**GC触发条件**
Go 会在以下情况触发 GC：
1. 内存分配超出限制：当内存分配超过`GOGC`配置值时触发 GC。
2. 手动调用`runtime.GC()`：可以通过调用`runtime.GC()`手动触发 GC，但不推荐频繁使用。
3. 内存使用量大幅上升：当内存使用量大幅上升时，GC 也会被触发。

**优化技巧**
为了减少 GC 的压力，可以采取以下优化技巧：
1. 避免大对象频繁分配：使用`sync.Pool`来重用对象，减少堆分配。
2. 减少不必要的指针：尽量使用值类型，减少指针的使用。
3. 控制 Goroutine 数量：避免 Goroutine 泄漏，减少不必要的内存占用。
4. 调整 GC 参数`GOGC`：通过调整`GOGC`参数，减少 GC 频率。
## 观察 GC
`GODEBUG` 变量可以控制运行时内的调试变量，参数以逗号分隔，格式为：`name=val`。 `gctrace=1` 后就可以使得垃圾收集器向标准错误流发出 GC 运行信息。
```rust
gc 1 @0.033s 0%: 0+0+0 ms clock, 0+0/0/0+0 ms cpu, 3->4->1 MB, 4 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 2 @0.035s 0%: 0+1.0+0 ms clock, 0+0/0/0+0 ms cpu, 3->4->1 MB, 4 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 3 @0.037s 3%: 0+1.0+1.0 ms clock, 0+1.0/5.0/0+18 ms cpu, 3->4->1 MB, 4 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 4 @0.041s 3%: 0+2.0+0 ms clock, 0+0.63/2.9/0.84+0 ms cpu, 3->6->2 MB, 4 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 5 @0.044s 4%: 0+1.1+0.50 ms clock, 0+0.57/3.9/0.58+9.1 ms cpu, 4->6->2 MB, 5 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 6 @0.047s 4%: 0+1.1+0 ms clock, 0+0.65/4.4/1.1+0 ms cpu, 4->6->2 MB, 5 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 7 @0.050s 5%: 0.50+1.6+0 ms clock, 9.1+0.067/0/0+0 ms cpu, 5->7->3 MB, 6 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 8 @0.053s 5%: 0+2.9+0 ms clock, 0+2.3/4.9/0+0 ms cpu, 6->8->3 MB, 7 MB goal, 0 MB stacks, 0 MB globals, 18 P
gc 9 @0.058s 5%: 0+2.1+0 ms clock, 0+0/6.0/0+0 ms cpu, 6->8->3 MB, 7 MB goal, 0 MB stacks, 0 MB globals, 18 P
```
1. `gc#`：GC 执行次数的编号，每次叠加。
2. `@#s`：自程序启动后到当前的具体秒数。
3. `#%`：自程序启动以来在 GC 中花费的时间百分比。
4. `#+...+#`：GC 的标记工作共使用的 CPU 时间占总 CPU 时间的百分比。
5. `#->#-># MB`：分别表示 GC 启动时, GC 结束时, GC 活动时的堆大小.
6. `#MB goal`：下一次触发 GC 的内存占用阈值。
7. `#P`：当前使用的处理器 P 的数量。

# 测试
**基本用法**
```shell
# 运行所有测试用例，在项目目录下运行
go test
go test ./path/to/test/directory

# 详细输出
go test -v

# 运行特定测试用例
go test -run TestMyFunction

# 运行基准测试
go test -bench .  # 运行所有基准测试
go test -bench=BenchmarkMyFunction

# 测试覆盖率
go test -cover

# 生成覆盖率报告
go test -coverprofile=coverage.out
go tool cover -html=coverage.out
```

**编写测试用例**
注意：（1）测试文件必须以 `_test.go` 结尾；（2）测试函数必须以 `Test` 开头，接收 `*testing.T` 参数；（3）使用 `t.Run()` 创建子测试；（4）使用 `testing.T` 的方法，如 `t.Error()`、`t.Fail()`、`t.Logf()` 等。 
示例：
```go
func TestMyFunction(t *testing.T) {
    testCases := []struct {
        name     string
        input    int
        expected int
    }{
        {"case1", 2, 4},
        {"case2", 3, 6},
    }
    for _, tc := range testCases {
        t.Run(tc.name, func(t *testing.T) {
            result := MyFunction(tc.input)
            if result != tc.expected {
                t.Errorf("expected %d, got %d", tc.expected, result)
            }
        })
    }
}
```

**编写基准测试**
注意：（1）基准测试函数以 `Benchmark` 开头；（2）接收 `*testing.B` 参数；（3）使用 `b.Run()` 创建子基准测试；（4）使用 `b.ReportAllocs()` 报告内存分配情况。 
示例：
```go
func BenchmarkMyFunction(b *testing.B) {
    for i := 0; i < b.N; i++ {
        MyFunction(42)
    }
}
```

**忽略测试**
使用 `t.Skip()` 跳过测试用例。

**表格驱动测试**
使用结构体数组 `[]struct` 定义多个测试用例，适用于数据驱动测试。

**总结**
`go test` 是一个功能强大的工具，涵盖从基本测试到性能测试的各种需求。通过合理使用选项和编写高效的测试用例，可以显著提升代码质量和开发效率。

# 编译
1. dlv
2. gdb

# 优化
**减少编译体积**
有两种方法：
（1）添加编译选项
```go
go env -w GOOS=linux
go env -w  GOARCH=arm64

go build -ldflags="-s -w" -o server main.go

-s：忽略符号表和调试信息。
-w：忽略DWARFv3调试信息，使用该选项后将无法使用gdb进行调试


go env -w GOOS=windows
go env -w  GOARCH=amd64
```
（2）使用 upx 减小体积
[upx](https://github.com/upx/upx) 是一个常用的压缩动态库和可执行文件的工具，通常可减少 50-70% 的体积。
```shell
# -9：最高压缩率
go build -o server main.go && upx -9 server
```

**upx 原理**
upx 压缩后的程序和压缩前的程序一样，无需解压仍然能够正常地运行，这种压缩方法称之为带壳压缩，压缩包含两个部分：（1）在程序开头或其他合适的地方插入解压代码；（2）将程序的其他部分压缩。执行时，也包含两个部分：（1）首先执行的是程序开头的插入的解压代码，将原来的程序在内存中解压出来；（2）再执行解压后的程序。也就是说，upx 在程序执行时，会有额外的解压动作，不过这个耗时几乎可以忽略。如果编译后的体积没什么要求的情况下，可以不使用 upx 来压缩。一般在服务器端独立运行的后台服务，无需压缩体积。
---

# 补充篇：Go 1.27 工程化与进阶

> [!info] 这一篇补的是原笔记没覆盖、但实际项目天天用的内容
> 模块化、Context、并发模式、HTTP/数据库、标准库、测试、性能分析、Go 1.27 新特性。
> 示例基于本机 **Go 1.27**，大部分也兼容 Go 1.22+（会标注版本）。

**补充篇目录**

- [[#一、Go Modules 与工程化]]
- [[#二、Context：取消、超时与传值]]
- [[#三、同步原语与并发模式]]
- [[#四、HTTP 服务与客户端]]
- [[#五、数据库编程：database/sql]]
- [[#六、标准库进阶]]
- [[#七、测试进阶]]
- [[#八、性能分析与优化]]
- [[#九、Go 1.27 新特性]]
- [[#十、常见坑与最佳实践]]
- [[#十一、学习路线（补充）]]

# 一、Go Modules 与工程化

## 1.1 从 GOPATH 到 Modules

Go 1.11 引入 Modules，Go 1.16 起默认开启。现在不需要把代码放到 `$GOPATH/src`，任何目录都能建项目。

```bash
mkdir shop && cd shop
go mod init example.com/shop    # 生成 go.mod
```

`go.mod`：

```go
module example.com/shop

go 1.27

require (
    github.com/gin-gonic/gin v1.10.0
    golang.org/x/sync v0.10.0
)
```

| 指令 | 作用 |
|---|---|
| `module` | 模块路径（也是 import 前缀） |
| `go` | 语言版本（影响语法/工具行为） |
| `require` | 依赖及版本 |
| `replace` | 替换依赖（本地调试、fork） |
| `exclude` | 排除某个版本 |
| `retract` | 声明某个版本作废 |
| `tool` | 声明工具依赖（Go 1.24+） |

## 1.2 日常命令

```bash
go mod tidy           # 增删依赖、整理 go.sum（最常用）
go get example.com/lib@v1.2.3
go get example.com/lib@latest
go get example.com/lib@none     # 删除依赖
go mod download       # 下载依赖到本地缓存
go mod why example.com/lib      # 为什么依赖它
go mod graph          # 依赖图
go list -m all        # 列出所有模块
go mod vendor         # 复制依赖到 vendor/
go mod verify         # 校验依赖完整性
```

> [!tip] 提交代码时
> `go.mod` 和 `go.sum` 都要提交；`vendor/` 看团队规范（很多团队不用）。
> CI 里跑 `go mod tidy && git diff --exit-code` 可以防止依赖漏提交。

## 1.3 版本选择：最小版本选择（MVS）

Go 不会选「最新版」，而是选**满足所有依赖要求的最小版本**。

```
A requires C v1.2.0
B requires C v1.3.0
→ 最终选 C v1.3.0（满足两者的最小版本）
```

升级依赖：

```bash
go get -u ./...          # 升级直接依赖（谨慎）
go get example.com/lib@v1.5.0
```

> [!warning] 不要盲目 `go get -u ./...`
> 可能引入不兼容变更；升级后跑测试，看 `go.mod` diff。

## 1.4 语义化版本与 /v2

Go Modules 要求语义化版本：`vMAJOR.MINOR.PATCH`。

- 不兼容升级（v2+）必须改模块路径：

```go
module example.com/lib/v2
```

```go
import "example.com/lib/v2"
```

- v0/v1 可以不写后缀。
- 伪版本（pseudo-version）用于没有打 tag 的 commit：`v0.0.0-20260101120000-abcdef123456`。

## 1.5 replace：本地调试与 fork

```go
replace example.com/lib => ../lib
replace example.com/lib => example.com/myfork/lib v1.2.3
```

> [!warning] replace 不要提交到生产
> 它会让构建依赖本地路径，CI/同事机器上直接失败。
> 调试完删掉，或用 `go.work` 做本地多模块开发。

## 1.6 go.work：多模块工作区

一个仓库多个模块时，不想互相 replace：

```bash
go work init ./service ./common
```

`go.work`：

```go
go 1.27

use (
    ./service
    ./common
)
```

- 工作区内模块互相引用，直接走本地代码。
- `GOWORK=off` 可以临时关闭。
- `go work sync` 同步依赖版本。

> [!tip] 单模块项目不需要 go.work
> 它主要解决「一个仓库多个 module」的本地联调。

## 1.7 包与导入

```go
package user

import (
    "fmt"
    "example.com/shop/internal/db"
)
```

规则：

- 一个目录一个包（可以有多个文件）。
- 包名小写、简短，不用下划线/驼峰。
- `main` 包生成可执行文件。
- `internal/` 下的包只能被父目录树内的代码导入（强制封装）。
- 禁止循环导入（A → B → A），用接口/事件解耦。
- `init()` 少用：隐式执行、难测试、顺序不直观。

## 1.8 推荐项目结构

```
shop/
├── cmd/
│   └── api/main.go          # 入口，只做组装
├── internal/
│   ├── user/                # 业务模块
│   │   ├── handler.go
│   │   ├── service.go
│   │   ├── repository.go
│   │   └── model.go
│   ├── order/
│   └── platform/            # 基础设施：db、redis、log
├── api/                     # OpenAPI/proto
├── configs/
├── migrations/
├── go.mod
└── Makefile
```

| 目录 | 作用 |
|---|---|
| `cmd/` | 可执行入口（一个子目录一个二进制） |
| `internal/` | 私有代码，外部模块不能 import |
| `pkg/` | 可被外部复用的库（不需要就别建） |
| `api/` | 接口定义（OpenAPI、proto） |
| `configs/` | 配置文件 |
| `migrations/` | 数据库迁移 |
| `test/` | 集成测试、测试数据 |

> [!warning] 不要为了「标准」建一堆空目录
> `pkg/`、`api/` 不是必须的；小项目 `cmd/` + `internal/` 足够。

## 1.9 工具链

| 工具 | 作用 |
|---|---|
| `gofmt` | 格式化（官方，必须） |
| `goimports` | 格式化 + 自动增删 import |
| `go vet` | 静态检查（官方） |
| `staticcheck` | 更强的静态分析 |
| `golangci-lint` | 聚合 linter（团队常用） |
| `air` | 热重载（开发） |
| `dlv` | 调试器 |
| `mockgen` | 生成 mock |

```bash
gofmt -w .
go vet ./...
staticcheck ./...
golangci-lint run
```

> [!tip] 把检查放进 CI
> `gofmt -l .` 有输出就失败；`go vet`、`golangci-lint` 作为流水线门禁。

## 1.10 编译与交叉编译

```bash
# 本机
go build -o bin/api ./cmd/api

# 交叉编译 Linux amd64（关闭 CGO）
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o bin/api ./cmd/api

# 减小体积
go build -trimpath -ldflags="-s -w" -o bin/api ./cmd/api

# 注入版本号
go build -ldflags="-X main.version=1.2.3" -o bin/api ./cmd/api
```

| 参数 | 作用 |
|---|---|
| `GOOS` / `GOARCH` | 目标系统/架构 |
| `CGO_ENABLED=0` | 静态编译，便于容器部署 |
| `-trimpath` | 去掉本地路径，构建可复现 |
| `-ldflags="-s -w"` | 去符号/调试信息，体积更小 |
| `-tags` | 构建标签（如 `integration`） |
| `-buildvcs=false` | 不嵌入 git 信息 |

> [!warning] `-s -w` 后不能调试
> 生产可以加，排查问题用带符号的构建；`upx` 压缩同理，慎用于需要 pprof/dlv 的场景。

---

# 二、Context：取消、超时与传值

## 2.1 为什么需要 Context

一个请求可能调用多个下游：DB、Redis、HTTP。任何一环超时/取消，都应该**通知所有相关 goroutine 退出**，避免泄漏和无效计算。

Context 就是这条「取消信号链」。

```go
ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
defer cancel()

if err := doSomething(ctx); err != nil {
    return err
}
```

## 2.2 常用 API

| API | 作用 |
|---|---|
| `context.Background()` | 根 Context（main、初始化） |
| `context.TODO()` | 还没想好用什么（占位） |
| `context.WithCancel(parent)` | 手动取消 |
| `context.WithTimeout(parent, d)` | 超时取消 |
| `context.WithDeadline(parent, t)` | 到时间点取消 |
| `context.WithValue(parent, k, v)` | 传请求级值 |
| `context.WithCancelCause(parent)` | 带取消原因（Go 1.20+） |
| `context.Cause(ctx)` | 取取消原因 |
| `context.AfterFunc(ctx, f)` | ctx 取消后执行 f（Go 1.21+） |
| `context.WithoutCancel(ctx)` | 脱离取消但保留值（Go 1.21+） |

## 2.3 取消与超时

```go
func handler(w http.ResponseWriter, r *http.Request) {
    ctx := r.Context()                       // 请求断开会自动取消

    ctx, cancel := context.WithTimeout(ctx, 2*time.Second)
    defer cancel()

    result, err := callDownstream(ctx)
    if err != nil {
        if errors.Is(err, context.DeadlineExceeded) {
            http.Error(w, "下游超时", http.StatusGatewayTimeout)
            return
        }
        http.Error(w, "内部错误", http.StatusInternalServerError)
        return
    }
    _ = result
}
```

带原因取消：

```go
ctx, cancel := context.WithCancelCause(parent)
cancel(errors.New("用户取消"))
fmt.Println(context.Cause(ctx))   // 用户取消
```

## 2.4 在循环/阻塞点检查取消

```go
for {
    select {
    case <-ctx.Done():
        return ctx.Err()
    default:
    }

    // 干活
}
```

> [!warning] 纯计算不会自动停
> Context 只是「信号」，不会杀 goroutine。循环里必须自己检查 `ctx.Done()`，否则取消无效。

## 2.5 传值

```go
type ctxKey string
const userIDKey ctxKey = "userID"

ctx = context.WithValue(ctx, userIDKey, 42)
id, ok := ctx.Value(userIDKey).(int)
```

规则：

- key 用**自定义类型**，避免包间冲突；不要用 string 裸 key。
- 只放**请求级**小数据（traceId、用户 id），不要放大对象/依赖。
- 不要把 Context 存进 struct 字段，作为第一个参数显式传递。
- `nil` Context 不合法；不确定用 `context.TODO()`。

## 2.6 常见坑

| 坑 | 后果 | 正解 |
|---|---|---|
| 忘记 `cancel()` | Context 泄漏、定时器不释放 | `defer cancel()` |
| 把 ctx 存 struct | 生命周期混乱 | 参数传递 |
| 用 `context.Background()` 替换请求 ctx | 请求断了还在跑 | 传 `r.Context()` |
| 在 ctx 里放依赖 | 隐式依赖、难测试 | 依赖注入 |
| 只创建 timeout 不检查 err | 超时被当成普通错误 | `errors.Is(err, context.DeadlineExceeded)` |
| 子 goroutine 不接收 ctx | 泄漏 | 启动时传入并 select |

---

# 三、同步原语与并发模式

## 3.1 Mutex / RWMutex

```go
type Counter struct {
    mu sync.Mutex
    n  int
}

func (c *Counter) Inc() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.n++
}

func (c *Counter) Get() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    return c.n
}
```

规则：

1. **Lock 后立刻 defer Unlock**，避免 panic/提前 return 死锁。
2. **不要复制已使用的 Mutex**（传值会复制锁）；含锁结构体用指针接收者/指针传递。
3. **锁的粒度尽量小**，但必须覆盖完整临界区。
4. **多把锁固定顺序**，避免死锁。
5. 读多写少用 `RWMutex`，但别迷信：竞争激烈时它可能更慢。

> [!warning] 不要锁住整个函数
> 在锁里做网络/DB 调用会长时间阻塞其他 goroutine；只锁共享状态。

## 3.2 WaitGroup（含 Go 1.25 的 Go 方法）

```go
var wg sync.WaitGroup
for i := 0; i < 3; i++ {
    wg.Add(1)
    go func(i int) {
        defer wg.Done()
        fmt.Println(i)
    }(i)
}
wg.Wait()
```

Go 1.25+：

```go
var wg sync.WaitGroup
wg.Go(func() { fmt.Println("task") })   // 自动 Add/Done
wg.Wait()
```

> [!warning] Add 必须在 Wait 之前
> 在 `Wait` 之后并发 `Add` 是未定义行为；子 goroutine 里再 `Add` 要确保父级还没 Wait 完。

## 3.3 Once / OnceFunc

```go
var once sync.Once
var cfg *Config

func GetConfig() *Config {
    once.Do(func() {
        cfg = loadConfig()
    })
    return cfg
}

// Go 1.21+
var loadOnce = sync.OnceFunc(func() { cfg = loadConfig() })
```

适合：单例初始化、只执行一次的清理。

## 3.4 sync.Pool

```go
var bufPool = sync.Pool{
    New: func() any { return new(bytes.Buffer) },
}

func process() {
    buf := bufPool.Get().(*bytes.Buffer)
    buf.Reset()
    defer bufPool.Put(buf)

    // 使用 buf
}
```

- 减少高频临时对象分配，降低 GC 压力。
- 池里的对象**随时可能被 GC 回收**，不能依赖它一定存在。
- 取出后要 Reset，避免脏数据。

## 3.5 sync.Map

```go
var m sync.Map
m.Store("a", 1)
v, ok := m.Load("a")
m.Delete("a")
m.Range(func(k, v any) bool { return true })
```

适合「读多写少、key 集合稳定」的场景；大多数情况普通 `map + Mutex` 更清晰、更快。

## 3.6 原子操作

```go
import "sync/atomic"

var counter atomic.Int64
counter.Add(1)
fmt.Println(counter.Load())

var flag atomic.Bool
flag.Store(true)
```

Go 1.19+ 提供类型化原子（`atomic.Int64`、`atomic.Bool`、`atomic.Pointer[T]`），比裸函数更安全。

> [!warning] 原子操作不能替代锁
> 多个字段需要一起保持一致时，用锁；原子只适合单个值的读改写。

## 3.7 Worker Pool（固定并发）

```go
func workerPool(jobs <-chan int, results chan<- int, workers int) {
    var wg sync.WaitGroup
    for i := 0; i < workers; i++ {
        wg.Go(func() {
            for job := range jobs {
                results <- job * 2
            }
        })
    }
    go func() {
        wg.Wait()
        close(results)
    }()
}
```

使用：

```go
jobs := make(chan int, 100)
results := make(chan int, 100)

go workerPool(jobs, results, 8)

for i := 0; i < 100; i++ {
    jobs <- i
}
close(jobs)

for r := range results {
    fmt.Println(r)
}
```

> [!tip] 并发数怎么定
> CPU 密集：`GOMAXPROCS` 左右；IO 密集：可更大，但要用压测确认。
> 不要无限制 `go func()`，会打爆内存/下游。

## 3.8 fan-out / fan-in

```go
// fan-out：多个 goroutine 消费同一输入
// fan-in：把多个输出合并到一个 channel
func fanIn(chs ...<-chan int) <-chan int {
    out := make(chan int)
    var wg sync.WaitGroup
    for _, ch := range chs {
        wg.Go(func() {
            for v := range ch {
                out <- v
            }
        })
    }
    go func() {
        wg.Wait()
        close(out)
    }()
    return out
}
```

## 3.9 Pipeline

```go
func gen(nums ...int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for _, n := range nums {
            out <- n
        }
    }()
    return out
}

func square(in <-chan int) <-chan int {
    out := make(chan int)
    go func() {
        defer close(out)
        for n := range in {
            out <- n * n
        }
    }()
    return out
}

for v := range square(gen(1, 2, 3)) {
    fmt.Println(v)
}
```

每阶段只负责一件事，靠 channel 组装。

## 3.10 errgroup：一错全停

```go
import "golang.org/x/sync/errgroup"

func fetchAll(ctx context.Context, urls []string) error {
    g, ctx := errgroup.WithContext(ctx)

    for _, url := range urls {
        url := url
        g.Go(func() error {
            req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
            if err != nil {
                return err
            }
            resp, err := http.DefaultClient.Do(req)
            if err != nil {
                return err
            }
            defer resp.Body.Close()
            return nil
        })
    }

    return g.Wait()   // 任一失败会取消 ctx，其余任务尽快退出
}
```

Go 1.22+ 循环变量每次迭代独立，`url := url` 可省略；保留也无害。

## 3.11 信号量：限制并发

```go
sem := make(chan struct{}, 10)   // 最多 10 个并发

for _, task := range tasks {
    sem <- struct{}{}            // 获取
    go func(task Task) {
        defer func() { <-sem }() // 释放
        handle(task)
    }(task)
}
```

或用 `golang.org/x/sync/semaphore`（支持权重/超时）。

## 3.12 限流：x/time/rate

```go
import "golang.org/x/time/rate"

limiter := rate.NewLimiter(10, 20)   // 每秒 10 个，桶容量 20

for {
    if err := limiter.Wait(ctx); err != nil {
        return err
    }
    // 处理请求
}
```

## 3.13 singleflight：合并重复请求

```go
import "golang.org/x/sync/singleflight"

var group singleflight.Group

func GetUser(ctx context.Context, id int) (*User, error) {
    v, err, _ := group.Do(fmt.Sprint(id), func() (any, error) {
        return loadUserFromDB(ctx, id)
    })
    if err != nil {
        return nil, err
    }
    return v.(*User), nil
}
```

同一 key 的并发请求只执行一次，适合缓存击穿场景。

## 3.14 Goroutine 泄漏

常见原因：

| 原因 | 例子 |
|---|---|
| 向无人接收的 channel 发送 | `ch <- v` 永远阻塞 |
| 从无人发送的 channel 接收 | `<-ch` 永远阻塞 |
| 忘记取消 Context | 定时任务一直跑 |
| 死循环没有退出条件 | `for {}` |
| 锁永远不释放 | 死锁 |

检测：

```bash
go test -race ./...
go test -run TestX -trace trace.out
# Go 1.27：goroutineleak profile
go tool pprof http://localhost:6060/debug/pprof/goroutineleak
```

> [!tip] 用 `goleak` 库
> `go.uber.org/goleak` 可以在测试结束时检查残留 goroutine，CI 里很好用。

## 3.15 Race Detector

```bash
go test -race ./...
go run -race main.go
go build -race -o app
```

- 能发现数据竞争，但有性能开销（2~20 倍），只在测试/排查时开。
- CI 里建议跑一次 `go test -race`。

## 3.16 select 常用模式

```go
// 超时
select {
case v := <-ch:
    fmt.Println(v)
case <-time.After(time.Second):
    fmt.Println("timeout")
}

// 取消
select {
case <-ctx.Done():
    return
case v := <-ch:
    _ = v
}

// 非阻塞
select {
case v := <-ch:
    _ = v
default:
    // 没有数据
}
```

> [!warning] 循环里不要用 time.After
> 每次 `time.After` 都会创建定时器，量大时内存/GC 压力大；用 `time.NewTimer` 复用或 `time.Ticker`。

---

# 四、HTTP 服务与客户端

## 4.1 最小 HTTP 服务

```go
package main

import (
    "encoding/json"
    "log/slog"
    "net/http"
)

func main() {
    mux := http.NewServeMux()

    mux.HandleFunc("GET /health", func(w http.ResponseWriter, r *http.Request) {
        w.WriteHeader(http.StatusOK)
        _, _ = w.Write([]byte("ok"))
    })

    mux.HandleFunc("GET /users/{id}", func(w http.ResponseWriter, r *http.Request) {
        id := r.PathValue("id")          // Go 1.22+ 路径参数
        writeJSON(w, http.StatusOK, map[string]string{"id": id})
    })

    slog.Info("listening", "addr", ":8080")
    if err := http.ListenAndServe(":8080", mux); err != nil {
        slog.Error("server stopped", "err", err)
    }
}

func writeJSON(w http.ResponseWriter, status int, v any) {
    w.Header().Set("Content-Type", "application/json; charset=utf-8")
    w.WriteHeader(status)
    _ = json.NewEncoder(w).Encode(v)
}
```

> [!tip] Go 1.22 的 ServeMux
> 支持 `"GET /users/{id}"` 这种「方法 + 路径参数」写法，简单项目可以不用第三方路由。
> 需要分组、中间件、参数校验时再上 chi/gin/echo。

## 4.2 中间件

```go
func logging(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        start := time.Now()
        next.ServeHTTP(w, r)
        slog.Info("http",
            "method", r.Method,
            "path", r.URL.Path,
            "cost", time.Since(start))
    })
}

mux := http.NewServeMux()
handler := logging(mux)
```

中间件签名：`func(http.Handler) http.Handler`，层层包裹。

## 4.3 请求体 JSON

```go
type CreateUserRequest struct {
    Name string `json:"name"`
    Age  int    `json:"age"`
}

func createUser(w http.ResponseWriter, r *http.Request) {
    var req CreateUserRequest
    dec := json.NewDecoder(r.Body)
    dec.DisallowUnknownFields()          // 可选：拒绝未知字段
    if err := dec.Decode(&req); err != nil {
        http.Error(w, "invalid json", http.StatusBadRequest)
        return
    }
    if req.Name == "" {
        http.Error(w, "name required", http.StatusBadRequest)
        return
    }
    writeJSON(w, http.StatusCreated, req)
}
```

> [!warning] 限制请求体大小
> 用 `http.MaxBytesReader(w, r.Body, 1<<20)` 防大 body 打爆内存。

## 4.4 服务器超时与优雅停机

```go
srv := &http.Server{
    Addr:              ":8080",
    Handler:           handler,
    ReadHeaderTimeout: 5 * time.Second,
    ReadTimeout:       10 * time.Second,
    WriteTimeout:      15 * time.Second,
    IdleTimeout:       60 * time.Second,
}

go func() {
    if err := srv.ListenAndServe(); err != nil && !errors.Is(err, http.ErrServerClosed) {
        slog.Error("listen", "err", err)
    }
}()

ctx, stop := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
defer stop()
<-ctx.Done()

shutdownCtx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
defer cancel()
_ = srv.Shutdown(shutdownCtx)
```

> [!warning] 默认 http.Server 没有超时
> 不设 `ReadHeaderTimeout`/`WriteTimeout` 会被慢连接拖住，生产必须配。

## 4.5 HTTP 客户端

```go
client := &http.Client{
    Timeout: 5 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns:        100,
        MaxIdleConnsPerHost: 10,
        IdleConnTimeout:     90 * time.Second,
    },
}

req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
if err != nil {
    return err
}
resp, err := client.Do(req)
if err != nil {
    return err
}
defer resp.Body.Close()

body, err := io.ReadAll(io.LimitReader(resp.Body, 1<<20))
if err != nil {
    return err
}
```

要点：

- 一定要设 `Timeout`。
- 一定要 `Close` body（并读完，连接才能复用）。
- 用 `NewRequestWithContext` 支持取消。
- 复用 `http.Client`，不要每次请求新建。

## 4.6 httptest

```go
func TestHandler(t *testing.T) {
    req := httptest.NewRequest(http.MethodGet, "/users/42", nil)
    rec := httptest.NewRecorder()

    mux.ServeHTTP(rec, req)

    if rec.Code != http.StatusOK {
        t.Fatalf("status = %d", rec.Code)
    }
}
```

Go 1.27 还提供 `httptest.NewTestServer`（配合 `testing/synctest` 做内存网络测试）。

---

# 五、数据库编程：database/sql

## 5.1 连接

```go
import (
    "database/sql"
    _ "github.com/go-sql-driver/mysql"
)

db, err := sql.Open("mysql", "user:pass@tcp(127.0.0.1:3306)/shop?parseTime=true")
if err != nil {
    return err
}
defer db.Close()

db.SetMaxOpenConns(20)
db.SetMaxIdleConns(10)
db.SetConnMaxLifetime(30 * time.Minute)
db.SetConnMaxIdleTime(5 * time.Minute)

ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
defer cancel()
if err := db.PingContext(ctx); err != nil {
    return err
}
```

- `sql.Open` 不会立即建连，`Ping` 才校验。
- 连接池参数按数据库承载能力调，不是越大越好。

## 5.2 查询

```go
var name string
err := db.QueryRowContext(ctx,
    "select name from users where id = ?", id).Scan(&name)
if errors.Is(err, sql.ErrNoRows) {
    return nil, ErrNotFound
}
if err != nil {
    return nil, err
}
```

多行：

```go
rows, err := db.QueryContext(ctx, "select id, name from users where age > ?", 18)
if err != nil {
    return err
}
defer rows.Close()

for rows.Next() {
    var id int64
    var name string
    if err := rows.Scan(&id, &name); err != nil {
        return err
    }
    // ...
}
if err := rows.Err(); err != nil {   // 别忘了
    return err
}
```

## 5.3 写入与事务

```go
tx, err := db.BeginTx(ctx, nil)
if err != nil {
    return err
}
defer tx.Rollback()   // 已 Commit 后再 Rollback 返回 ErrTxDone，安全

res, err := tx.ExecContext(ctx,
    "insert into orders(user_id, amount) values (?, ?)", userID, amount)
if err != nil {
    return err
}
orderID, _ := res.LastInsertId()

if _, err := tx.ExecContext(ctx,
    "update accounts set balance = balance - ? where user_id = ?", amount, userID); err != nil {
    return err
}

return tx.Commit()
```

## 5.4 NULL 值

```go
var email sql.NullString
err := db.QueryRow("select email from users where id = ?", id).Scan(&email)
if email.Valid {
    fmt.Println(email.String)
}
```

或使用指针 `*string`（Scan 支持）。

## 5.5 预编译语句

```go
stmt, err := db.PrepareContext(ctx, "select name from users where id = ?")
if err != nil {
    return err
}
defer stmt.Close()

var name string
err = stmt.QueryRowContext(ctx, id).Scan(&name)
```

高频 SQL 预编译可减少解析开销；简单场景直接 `QueryContext` 也行（驱动会缓存）。

## 5.6 常用库

| 库 | 说明 |
|---|---|
| `database/sql` | 标准库，足够大多数场景 |
| `sqlx` | 结构体扫描、命名参数，轻量增强 |
| `GORM` | 全功能 ORM，CRUD 快，复杂 SQL 要谨慎 |
| `sqlc` | 从 SQL 生成类型安全代码（推荐喜欢写 SQL 的团队） |
| `ent` | 图式 ORM，适合复杂关系 |

> [!tip] 选型
> 喜欢可控 SQL → `database/sql` + `sqlc`/`sqlx`。
> 快速 CRUD、团队熟 GORM → GORM。
> 不要为了 ORM 把复杂查询写成一堆链式调用。

---

# 六、标准库进阶

## 6.1 log/slog（Go 1.21+）

结构化日志，标准库自带，新项目优先用 `slog` 而不是 `log`。

```go
import "log/slog"

logger := slog.New(slog.NewJSONHandler(os.Stdout, &slog.HandlerOptions{
    Level: slog.LevelInfo,
}))

logger.Info("order created",
    "orderId", 1001,
    "userId", 42,
    "amount", 99.5)

logger.Error("pay failed", "err", err)
```

输出：

```json
{"time":"2026-11-29T00:30:00+08:00","level":"INFO","msg":"order created","orderId":1001,"userId":42,"amount":99.5}
```

常用：

```go
slog.Debug("debug")
slog.Warn("warn")

withTrace := slog.Default().With("traceId", traceID)
withTrace.Info("with fields")
```

> [!tip] 日志规范
> 用 key-value，不要拼字符串；错误用 `"err", err`；敏感字段脱敏。
> 需要 traceId 时从 context 取，别每个函数都传 logger。

## 6.2 slices / maps（Go 1.21+）

```go
import (
    "maps"
    "slices"
)

nums := []int{3, 1, 2}
slices.Sort(nums)                 // [1 2 3]
slices.Contains(nums, 2)          // true
slices.Index(nums, 3)             // 2
slices.Compact(nums)              // 去重（相邻）
slices.Clone(nums)                // 浅拷贝
slices.Reverse(nums)
slices.Max(nums)
slices.Min(nums)

m := map[string]int{"a": 1, "b": 2}
keys := slices.Collect(maps.Keys(m))     // map key → slice
values := slices.Collect(maps.Values(m))
m2 := maps.Clone(m)
```

> [!warning] slices.Compact 只去「相邻」重复
> 先去重排序，或用 map 去重；`slices.Compact` 不会全局去重。

## 6.3 errors：包装、判断、合并

```go
// 包装
err := fmt.Errorf("query user: %w", sql.ErrNoRows)

// 判断
errors.Is(err, sql.ErrNoRows)     // true

// 提取
var pe *os.PathError
errors.As(err, &pe)

// 合并（Go 1.20+）
err = errors.Join(err1, err2)
```

> [!warning] `%v` 会丢错误链
> 用 `%w` 才能让上层 `errors.Is/As` 识别；不要用 `err.Error()` 重新 `errors.New`。

## 6.4 time

```go
now := time.Now()
fmt.Println(now.Format("2006-01-02 15:04:05"))
fmt.Println(now.UTC())

d, _ := time.ParseDuration("1h30m")
fmt.Println(d)

t, err := time.Parse("2006-01-02", "2026-11-29")

timer := time.NewTimer(2 * time.Second)
defer timer.Stop()

ticker := time.NewTicker(time.Second)
defer ticker.Stop()
```

> [!warning] Go 的时间格式是「参考时间」
> `2006-01-02 15:04:05` 不是随意写的，是 Go 的固定参考时间；写错就格式化失败。

## 6.5 io / bufio

```go
// 读取整个文件（小文件）
data, err := os.ReadFile("a.txt")

// 流式读取
f, err := os.Open("a.txt")
defer f.Close()

scanner := bufio.NewScanner(f)
for scanner.Scan() {
    fmt.Println(scanner.Text())
}
if err := scanner.Err(); err != nil { ... }

// 复制
_, err = io.Copy(dst, src)

// 限制读取大小
r := io.LimitReader(f, 1<<20)
```

> [!warning] Scanner 默认单行 64KB
> 超长行要 `scanner.Buffer(make([]byte, 1024*1024), 1024*1024)`；否则报 `token too long`。

## 6.6 os / filepath

```go
os.ReadFile("a.txt")
os.WriteFile("b.txt", []byte("hi"), 0644)
os.MkdirAll("/data/logs", 0755)
os.Remove("a.txt")

filepath.Join("data", "a.txt")
filepath.Ext("a.txt")
filepath.Base("/data/a.txt")
filepath.WalkDir("/data", func(path string, d fs.DirEntry, err error) error {
    return nil
})
```

`os.Root`（Go 1.24+）：限制在某个目录内，防路径穿越。

```go
root, err := os.OpenRoot("/data")
if err != nil { ... }
defer root.Close()

f, err := root.Open("a.txt")   // 不能访问 /data 之外
```

## 6.7 embed（Go 1.16+）

```go
import "embed"

//go:embed static/*
var staticFS embed.FS

http.Handle("/static/", http.FileServer(http.FS(staticFS)))
```

把静态文件/模板/SQL 编进二进制，部署方便。

## 6.8 flag 与环境变量

```go
var port = flag.Int("port", 8080, "listen port")
flag.Parse()

// 环境变量优先
if p := os.Getenv("PORT"); p != "" {
    if v, err := strconv.Atoi(p); err == nil {
        *port = v
    }
}
```

生产配置建议：环境变量 > 配置文件 > 默认值。

## 6.9 正则

```go
re := regexp.MustCompile(`^1[3-9]\d{9}$`)
re.MatchString("13800138000")
re.FindStringSubmatch("...")
```

> [!warning] 每次调用都 Compile 很慢
> 把 `regexp.MustCompile` 放到包级变量，复用。

## 6.10 JSON 与 Go 1.27 的 json/v2

标准 `encoding/json`：

```go
type User struct {
    ID        int64  `json:"id"`
    Name      string `json:"name"`
    CreatedAt time.Time `json:"createdAt"`
}

b, err := json.Marshal(user)
err = json.Unmarshal(b, &user)
```

Go 1.27 新增 `encoding/json/v2`（包名 `json`，通常别名 `jsonv2`），默认更严格、支持选项：

```go
import jsonv2 "encoding/json/v2"

b, err := jsonv2.Marshal(user)
err = jsonv2.Unmarshal(b, &user)
```

> [!tip] 迁移建议
> 老代码继续用 `encoding/json`（Go 1.27 已用 v2 实现提升性能，保持兼容）。
> 新项目想用更严格的语义再引入 `json/v2`；注意 API/行为差异，别混用类型标签。

---

# 七、测试进阶

## 7.1 表驱动 + 子测试

```go
func TestAdd(t *testing.T) {
    cases := []struct {
        name string
        a, b int
        want int
    }{
        {"positive", 1, 2, 3},
        {"negative", -1, -2, -3},
        {"zero", 0, 0, 0},
    }

    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            t.Parallel()
            if got := Add(tc.a, tc.b); got != tc.want {
                t.Fatalf("Add(%d,%d) = %d, want %d", tc.a, tc.b, got, tc.want)
            }
        })
    }
}
```

## 7.2 清理与辅助

```go
func TestDB(t *testing.T) {
    db := setupDB(t)
    t.Cleanup(func() { db.Close() })

    t.Helper()   // 标记辅助函数，报错行号指向调用方
}
```

## 7.3 httptest

```go
func TestCreateUser(t *testing.T) {
    body := strings.NewReader(`{"name":"张三","age":18}`)
    req := httptest.NewRequest(http.MethodPost, "/users", body)
    req.Header.Set("Content-Type", "application/json")
    rec := httptest.NewRecorder()

    mux.ServeHTTP(rec, req)

    if rec.Code != http.StatusCreated {
        t.Fatalf("status = %d, body = %s", rec.Code, rec.Body.String())
    }
}
```

## 7.4 Fuzzing（Go 1.18+）

```go
func FuzzParsePhone(f *testing.F) {
    f.Add("13800138000")
    f.Fuzz(func(t *testing.T, s string) {
        _ = ParsePhone(s)   // 只要不 panic 就算通过
    })
}
```

```bash
go test -fuzz=FuzzParsePhone -fuzztime=10s
```

## 7.5 synctest：测试并发/时间（Go 1.25+）

```go
import "testing/synctest"

func TestTimeout(t *testing.T) {
    synctest.Test(t, func(t *testing.T) {
        start := time.Now()

        ctx, cancel := context.WithTimeout(context.Background(), time.Second)
        defer cancel()
        <-ctx.Done()

        if got := time.Since(start); got != time.Second {
            t.Fatalf("got %v", got)   // 假时钟，瞬间完成
        }
    })
}
```

- 在「气泡」里，`time` 是假时钟，`time.Sleep` 瞬间完成。
- 适合测试超时、定时任务、并发协调。
- Go 1.27 的 `httptest.NewTestServer` 可配合做内存网络测试。

## 7.6 Mock

```go
type UserRepo interface {
    FindByID(ctx context.Context, id int64) (*User, error)
}

type fakeRepo struct {
    users map[int64]*User
}

func (f *fakeRepo) FindByID(ctx context.Context, id int64) (*User, error) {
    u, ok := f.users[id]
    if !ok { return nil, ErrNotFound }
    return u, nil
}
```

- 优先手写 fake（简单、可控）。
- 需要大量 mock 时用 `mockgen` 或 `testify/mock`。
- 不要 mock 第三方库，包装成自己的接口再 mock。

## 7.7 集成测试

```go
//go:build integration

package user_test
```

```bash
go test -tags=integration ./...
```

用 Testcontainers 起真实 MySQL/Redis，别连开发/生产库。

## 7.8 测试命令

```bash
go test ./...
go test -race ./...
go test -cover ./...
go test -coverprofile=cover.out ./... && go tool cover -html=cover.out
go test -run TestUser -v
go test -bench . -benchmem
go test -count=1 -shuffle=on ./...
```

> [!tip] CI 必跑
> `go test -race ./...` + `go vet ./...` + `gofmt -l .`；有集成测试再加 `-tags=integration`。

---

# 八、性能分析与优化

## 8.1 Benchmark

```go
func BenchmarkParse(b *testing.B) {
    b.ReportAllocs()
    for i := 0; i < b.N; i++ {
        _ = Parse("13800138000")
    }
}

func BenchmarkParallel(b *testing.B) {
    b.RunParallel(func(pb *testing.PB) {
        for pb.Next() {
            _ = Parse("13800138000")
        }
    })
}
```

```bash
go test -bench=BenchmarkParse -benchmem -count=5
```

看 `ns/op`（耗时）、`B/op`（内存）、`allocs/op`（分配次数）。

## 8.2 pprof

```go
import (
    "net/http"
    _ "net/http/pprof"
)

go func() {
    _ = http.ListenAndServe("localhost:6060", nil)
}()
```

```bash
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/profile?seconds=30
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/heap
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/goroutine
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/block
go tool pprof -http=:8081 http://localhost:6060/debug/pprof/mutex
```

| Profile | 看什么 |
|---|---|
| `profile`（CPU） | 哪里最耗 CPU |
| `heap` | 哪里分配多/内存占用 |
| `goroutine` | 协程数量与阻塞栈 |
| `block` | 阻塞在锁/channel 的时间 |
| `mutex` | 锁竞争 |

> [!warning] pprof 端口不要暴露公网
> 它会泄露调用栈/内存信息；只在内网或临时开启。

## 8.3 逃逸分析

```bash
go build -gcflags="-m" ./...
```

输出 `escapes to heap` 表示变量分配到堆。常见原因：

- 返回局部变量指针。
- 把变量放进 interface/闭包。
- 切片/ map 扩容。

> [!tip] 不要为了「零逃逸」牺牲可读性
> 先 benchmark，确认热点再优化；`-m` 输出很多，别逐行抠。

## 8.4 减少分配

```go
// ❌ 频繁字符串拼接
s := ""
for _, v := range list { s += v }

// ✅ strings.Builder
var b strings.Builder
b.Grow(1024)
for _, v := range list { b.WriteString(v) }
s := b.String()

// ✅ 预分配切片
out := make([]int, 0, len(in))

// ✅ 数字转字符串
strconv.Itoa(n)   // 比 fmt.Sprintf 快
```

## 8.5 GC 调优

```bash
GOGC=100        # 默认：堆增长 100% 触发 GC
GOMEMLIMIT=1GiB # 软内存上限（Go 1.19+）
GODEBUG=gctrace=1
```

- `GOGC` 调大：GC 次数少、内存高；调小：GC 频繁、内存低。
- `GOMEMLIMIT` 适合容器，防止 OOM；不是硬限制。
- Go 1.26 起默认启用 Green Tea GC（降低小对象扫描开销）。

## 8.6 go tool trace

```bash
go test -trace trace.out
go tool trace trace.out
```

看 goroutine 调度、GC、阻塞、网络等待。

## 8.7 优化顺序

1. **先测量**：benchmark/pprof，别猜。
2. **找瓶颈**：CPU、内存、锁、IO、GC。
3. **改一处，测一次**。
4. **保持可读性**：没有数据支撑的「优化」都是负债。

---

# 九、Go 1.27 新特性

## 9.1 泛型方法

Go 1.27 之前，方法不能有自己的类型参数；现在可以：

```go
type Pair[T any] struct {
    A, B T
}

func (p Pair[T]) Map[U any](f func(T) U) Pair[U] {
    return Pair[U]{A: f(p.A), B: f(p.B)}
}

p := Pair[int]{A: 1, B: 2}.Map(func(i int) string { return strconv.Itoa(i) })
```

> 注意：泛型方法不能「只」用方法自己的类型参数去实现接口方法（接口方法不能有类型参数），设计 API 时注意。

## 9.2 结构体字面量支持嵌入字段名

```go
type Habitat struct {
    Burrow string
}

type Gopher struct {
    Name string
    Habitat
}

g := Gopher{
    Name:   "Gopher",
    Burrow: "Burrow #42",   // Go 1.27 可以直接写嵌入字段的字段名
}
```

## 9.3 函数类型推断扩展

```go
type IntFormatter func(int) string

func GenericFormatter[T any](v T) string {
    return fmt.Sprintf("value: %v", v)
}

formatters := []IntFormatter{GenericFormatter}   // 自动推断 T=int
fn := IntFormatter(GenericFormatter)
ch := make(chan IntFormatter, 1)
ch <- GenericFormatter
```

## 9.4 标准库

| 新增 | 说明 |
|---|---|
| `encoding/json/v2` | 更严格、可配置的 JSON；`jsontext` 做流式 |
| `uuid` | 原生 UUID（`uuid.New()`、`NewV7()`、`Parse`） |
| `runtime/pprof` goroutineleak | 检测永久阻塞的 goroutine |
| `httptest.NewTestServer` | 内存网络测试，配合 `synctest` |
| `crypto/mldsa` | 后量子签名（FIPS 204） |
| `simd` / `simd/archsimd` | 实验性 SIMD |

```go
import "uuid"

id := uuid.New()
fmt.Println(id.String())

id7 := uuid.NewV7()   // 时间有序，适合做数据库主键
```

## 9.5 工具链

- `go fix` 新增 modernizer：`atomictypes`、`embedlit`、`slicesbackward`、`unsafefuncs`。
- `go doc package@version` 可查指定版本文档。
- `go mod tidy` 自动整理 require 块。
- 小对象分配优化（<80B 最多快 30%）。

## 9.6 版本演进速查（1.22 → 1.27）

| 版本 | 关键特性 |
|---|---|
| 1.22 | 循环变量每次迭代独立、`range int`、`math/rand/v2`、ServeMux 方法/路径参数 |
| 1.23 | `iter` 迭代器、`range` over func、`unique` 包 |
| 1.24 | 泛型类型别名、`os.Root`、`weak`、`testing.B.Loop`、`omitzero`、`tool` 指令 |
| 1.25 | `testing/synctest`、`sync.WaitGroup.Go`、trace flight recorder |
| 1.26 | Green Tea GC 默认、cgo 开销降低、实验性 `simd` |
| 1.27 | 泛型方法、嵌入字段字面量、`json/v2`、`uuid`、goroutineleak |

> [!warning] 语言特性受 go.mod 版本影响
> 比如「循环变量每次迭代独立」只在 `go 1.22+` 的模块生效；老模块即使新编译器也保持旧语义。
> 升级 Go 版本时，先看 `go.mod` 的 `go` 指令。

---

# 十、常见坑与最佳实践

## 10.1 高频坑

| # | 坑 | 现象 | 正解 |
|---|---|---|---|
| 1 | nil 接口 | `err != nil` 但底层是 nil 指针 | 返回 nil 时直接 `return nil` |
| 2 | 切片共享底层数组 | 改 b 影响 a | `slices.Clone` / 三索引切片 |
| 3 | append 覆盖 | 多个切片共享容量 | 预分配或拷贝 |
| 4 | map 并发读写 | 直接 panic | `sync.Map`/锁 |
| 5 | 循环变量捕获 | 所有 goroutine 拿到最后一个值 | Go 1.22+ 或局部变量 |
| 6 | defer 在循环里 | 资源延迟到最后才释放 | 拆函数/显式 Close |
| 7 | time.After 在循环里 | 定时器堆积 | Timer 复用 |
| 8 | goroutine 泄漏 | 内存/协程数持续涨 | ctx + 退出路径 |
| 9 | 锁复制 | 锁失效/竞态 | 指针接收者，不复制 |
| 10 | `recover` 不在 defer 里 | 无效 | `defer func(){ recover() }()` |
| 11 | 错误用 `%v` 包装 | `errors.Is` 失效 | `%w` |
| 12 | HTTP 客户端没超时 | 请求永久挂起 | `Timeout` + ctx |
| 13 | 忘关 resp.Body | 连接泄漏 | `defer resp.Body.Close()` |
| 14 | rows 没 Close/Err | 连接泄漏/漏错 | `defer rows.Close()` + `rows.Err()` |
| 15 | JSON 数字精度 | 大整数变 float | `json.Number` / string |
| 16 | 时间格式写错 | 解析失败 | 用 `2006-01-02` 参考时间 |
| 17 | 字符串大量拼接 | O(n²) | `strings.Builder` |
| 18 | 不设 GOMEMLIMIT | 容器 OOM | 设内存上限 + 压测 |
| 19 | 用 panic 做业务错误 | 服务崩溃 | 返回 error |
| 20 | init 里做重活 | 启动慢/难测试 | 显式初始化 |

## 10.2 nil 接口示例

```go
type MyError struct{}
func (e *MyError) Error() string { return "my error" }

func bad() error {
    var e *MyError = nil
    return e            // ❌ 返回的 error 非 nil（类型信息不为 nil）
}

func good() error {
    return nil          // ✅
}
```

## 10.3 切片共享

```go
a := []int{1, 2, 3, 4}
b := a[:2]
b = append(b, 99)   // 可能覆盖 a[2]
fmt.Println(a)      // [1 2 99 4]
```

需要独立副本：`b := slices.Clone(a[:2])`。

## 10.4 最佳实践

1. **错误是值**：返回 `error`，不要 panic（除非不可恢复）。
2. **接口由使用方定义**，越小越好（io.Reader/Writer 是典范）。
3. **接受接口，返回结构体**。
4. **context 作为第一个参数**，不要存 struct。
5. **并发由调用方决定**：库函数别偷偷起 goroutine。
6. **channel 由发送方关闭**，不要从接收方关。
7. **锁保护状态，channel 传递数据**。
8. **先写测试，再优化**。
9. **gofmt + go vet + race** 是底线。
10. **保持简单**：Go 的哲学是「少即是多」。

---

# 十一、学习路线（补充）

## 11.1 阶段

| 阶段 | 内容 |
|---|---|
| 1 | 语法、切片/map/string、struct、接口、错误处理 |
| 2 | 泛型、goroutine、channel、context、sync |
| 3 | 标准库：net/http、database/sql、encoding/json、slog |
| 4 | 测试、benchmark、pprof、race |
| 5 | 工程化：modules、项目结构、CI、Docker |
| 6 | 实战：REST API、短链、爬虫、网关 |

## 11.2 练手项目

1. **短链接服务**：HTTP + 数据库 + Redis + 限流。
2. **并发爬虫**：worker pool + 限流 + 去重。
3. **文件服务**：上传下载、断点续传、对象存储。
4. **简易网关**：反向代理 + 中间件 + 熔断。
5. **任务调度器**：cron + 分布式锁 + 重试。

## 11.3 资源

- 官方文档：<https://go.dev/doc/>
- Go Blog：<https://go.dev/blog/>
- Effective Go：<https://go.dev/doc/effective_go>
- Go by Example：<https://gobyexample.com/>
- 《Go 语言程序设计》《Go 并发编程实战》

> [!tip] 相关笔记
> Web/HTTP：[[Web 开发基础 学习笔记]]；缓存与分布式锁：[[Redis 学习笔记]]；
> 消息队列：[[消息队列 学习笔记]]；微服务概念：[[Spring Cloud 学习笔记]]。

> [!success] 最后
> Go 的难点不在语法，而在**并发模型、错误处理、工程化**。
> 把 context、channel、goroutine 生命周期这三件事写对，再谈性能和框架。
