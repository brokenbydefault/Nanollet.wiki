Before following this guide, make sure that you have installed the basic stuff:
-	Golang
-	Git
-	Mingw-w64

To get the Nanollet:
1.	`go get -x github.com/BrokenByDefault/Nanollet`

To install the Sciter:
1.	Download the [Sciter](https://sciter.com/download/)
2.	Copy the `bin\64\sciter.dll` into the Nanollet directory

To compile the Nanollet:
1.	`go generate`
2.	`go build`

If you want to hide the console and make everything more compact, you should use the command instead:

    go build -a -ldflags "-H=windowsgui -extldflags '-static' -s -w" 
