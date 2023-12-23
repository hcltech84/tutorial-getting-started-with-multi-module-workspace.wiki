```bash
mkdir workspace
cd workspace
mkdir hello
cd hello
go mod init example.com/hello
go get golang.org/x/example/hello/reverse
touch hello.go
```

```go
package main

import (
  "fmt"
  "golang.org/x/example/hello/reverse"
)

func main() {
  fmt.Println(reverse.String("Hello"))
}
```

```bash
go run .
```