Here are a few examples you can run!

### Defining a Quadratic
```
include "symbol.min"
set x to new eq_var("x")
set expr to x^2 + 2*x + 1
goproc print as expr
```

### Getting the quadratics derivative
**Note: Continues off of the last example
```
set d to goproc derive as expr("x")
goproc print as d
```

### Simplifying that derivative
**Note: Continues off of the last example
```
set d to goproc simplify(d)
goproc print as d
```