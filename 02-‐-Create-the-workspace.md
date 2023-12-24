If you want to write more than one module in your project, use Go workspace.

```bash
# Init a workspace with module 1
cd workspace
go work init ./hello
go run ./hello

# Download module 2 from external
git clone https://go.googlesource.com/example

# Use module 2 as your own module.
go work use ./example/hello

# Now you can add your own code into module 2 and call this code from module 1:
## Add a function Int() to module 2
touch example/hello/reverse/init.go
## Use function Int() in module 1
code hello/hello.go
```