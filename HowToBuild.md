# How to build

At first, make `/tmp/gnuplot.go` directory:

``` bash
% mkdir /tmp/gnuplot.go/
```

First, write golang code by this library.

One of most simple list is following (let filename is `sample1.go`):

``` golang
package main

import (
	"github.com/yassu/gnuplot.go"
)

func main() {
	fun := gnuplot.NewFunction2d()
	fun.SetF(func(x float64) float64 {
		return x * x
	})

	graph := gnuplot.NewGraph2d()
	graph.AppendFunc(*fun)
	graph.Run()
}
```

However, this list have some problems.
Anyways, we will force to run.

``` bash
% go run sample1.go
```

This command makes `exec.gnu` file.
Next, we enter

``` bash
% gnuplot exec.gnu
```

Then, Graph of y=x<sup>2</sup> is plotted.
By enter enter key in your prompt, you can finish gnuplot.

![sample1.png](assets/sample1.png)
