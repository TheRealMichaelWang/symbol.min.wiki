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

### Matching a Pattern
```
include "symbol.min"
set x to new eq_var("x")

set a to new match(100, #any)
set b to new match(101, #any)
set c to new match(102, extern typeof(#eq_num))
set pattern to a * x^2 + 2*x + c

set expr to 38 * x^2 + 19 * x + 100

set map to new map
extern print(goproc match as pattern(expr, map))
goproc print as goproc find as map(100)
goproc print as goproc find as map(101)
goproc print as goproc find as map(102)
```