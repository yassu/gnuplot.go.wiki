# Basic Syntax

Following first list of `gnuplot.go` maked as `sample1.go` has two problems.

![sample1.png](assets/sample1.png)

Let solve some problems.

* curves does not look just curve
* it is showed ugly title

At first, see `exec.gnu` to understand idea of this project:

``` gnuplot
plot "/tmp/gnuplot.go/562267469", ;
pause -1;
```

By this, we can understand this program just plot data, not a function.

In gnuplot, default style for plotting is above.
So, we want to make program

``` gnuplot
plot "/tmp/gnuplot.go/562267469" with lines, ;
```

For this, we can change style of plot by `gnuplot.go` as following:

``` go
package main

import (
	"github.com/yassu/gnuplot.go"
)

func main() {
	fun := gnuplot.NewFunction2d()
	fun.Configure("w", []string{"lines"})
	fun.SetF(func(x float64) float64 {
		return x * x
	})

	graph := gnuplot.NewGraph2d()
	graph.AppendFunc(*fun)
	graph.Run()
}
```

`Function2d.Configure(key string, vals []string)` change style of the function.
Note that `vals==[]string{}` for all configure is default.
If vals are empty, output is none for a configure.

For solving second problem, there is two ways.
First way is `notitle` in function configure and second way is `set nokey` in
graph configure.

For this purpose, you can write

``` go
package main

import (
	"github.com/yassu/gnuplot.go"
)

func main() {
	fun := gnuplot.NewFunction2d()
	fun.Configures(map[string][]string{
		"w":       []string{"lines"},
		"notitle": []string{"true"},
	})
	fun.SetF(func(x float64) float64 {
		return x * x
	})

	graph := gnuplot.NewGraph2d()
	graph.AppendFunc(*fun)
	graph.Run()
}
```

or

``` go
package main

import (
	"github.com/yassu/gnuplot.go"
)

func main() {
	fun := gnuplot.NewFunction2d()
	fun.Configure("w", []string{"lines"})
	fun.SetF(func(x float64) float64 {
		return x * x
	})

	graph := gnuplot.NewGraph2d()
	graph.Configure("key", []string{"false"})
	graph.AppendFunc(*fun)
	graph.Run()
}
```

![sample2.png](assets/sample2.png)
