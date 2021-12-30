# Write a Symbolic Math Library in Minima!
  Programming a calculator is a ritual that *every* programmer has undertaken. It's a coming-of-age of sorts, and one history might have an explanation for: Computers, from their very inception, we’re  designed for this exact purpose. With less than half of winter break left(if you go to a crappy LAUSD school), I had thought it would be very useful, *or at the very least, super interesting* to utilize a symbolic math library in mat class.

  Throughout the duration of this article, you will create a calculator - however, unlike most plebeian script kiddies, our calculator will be able to support:
  - derivatives
  - expression simplification
  - pattern matching and substitution

# Grab some Dependencies
  Because we are going to be using Minima in a very special manner to create our calculator, it would be much simpler to work with the executable and perform manual installation. **Read this segment carefully!**
  - Create a folder called ```mycalc```, or whatever other name you see fit. Ultimately, all the dependencies necessary to run our calculator will be stored in this folder.
  - Download the [minima executable](https://github.com/TheRealMichaelWang/minima/releases/download/0.2.1/minima.exe), and place the ```.exe``` file in the ```mycalc``` folder. If you are on Linux, or using another non-windows operating system, you will have to compile and build the [C-source of Minima](https://github.com/TheRealMichaelWang/minima).
  - Go to the [Standard Library folder in Minima's repository](https://github.com/TheRealMichaelWang/minima/tree/main/stl) and download the following files: ```list.min```, ```map.min```, and ```union.min```. Ensure that those files are placed in the ```mycalc``` folder.
    - ```list.min``` implements a linked list
    - ```map.min``` implements a hash map, a.k.a. dictionary
    - ```union.min``` implements a disjoint set union
  - Create another folder inside ```mycalc``` and name it ```symbol```

# Object-Hierarchy
  It is *painfully obvious* that expressions are **not** a string, but rather a tree or stack. We're going to go with the Minima OOP approach by using a tree to represent an expression simply because trees are simpler to analyze.

For example, (x + 1)^2 would be represented with objects like:
```
power
|   \
add  \
| \   2
x  1
```

  In order to create a tree-like structure, we're going to have to define *records*, the Minima equivalent of a class or struct. Of course implementations can very, but ultimately every record in our calculator is going to be derived from one base class, ```eq_entity``` (short for equation entity). In ```eq_entity``` we will not implement an *initializer*, the Minima equivalent of a constructor, simply because it is an abstract class. However we will define behavior for operability with [operator overloads](https://github.com/TheRealMichaelWang/minima/wiki/Operator-Overloading). 

Ultimately, the four child classes of ```eq_entity``` will be ```eq_num```, ```eq_var```, ```eq_uni_op```, and ```eq_bin_op``` which implements:
  - ```eq_num``` implements a numerical type
  - ```eq_var``` implements a variable type
  - ```eq_uni_op``` implements a unary operator
  - ```eq_bin_op``` implements a binary operator

Furthermore, we can create two subclasses of ```eq_entity``` to implement common behavior between objects with children (defined as whether it points to another ```eq_entity```), and objects without any. 
  - ```eq_leaf``` will implement the common behavior between ```eq_var``` and ```eq_num```
  - ```eq_node``` will implement the common behavior between ```eq_bin_op``` and ```eq_uni_op```

# Defining Behavior for our Records
  The two (three including the parent record) easiest records to implement would be ```eq_node``` and it's two children, ```eq_num``` and ```eq_var```. Create a file inside ```symbol``` and name it ```core.txt```. Open that file, and we'll jump straight into coding. 
**Note:** We'll only define constructors and the record-hagiarchy in ```core.txt``` 

Type in, or copy-and-paste the following code-snippet:
```
record eq_leaf extends eq_entity {
	obj

	proc init(obj) {
		set this.obj to obj
	}
}
```
I know ```eq_entity``` hasn't been implemented yet, we'll get to that later. Inside ```eq_leaf```, we define the property ```obj``` which stores either a numerical or a variable. We also implement a common constructor for both ```eq_var``` and ```eq_num```.

Type in, or copy-and-paste the following code-snippet:
```
record eq_var extends eq_leaf
record eq_num extends eq_leaf
```
Because the constructor is already implemented in the record ```eq_leaf``` we can bypass typing in curly-brackets! Isn't that neat? Defining ```eq_entity``` as a parent class is also super useful when it comes to printing. Tada! That's all it took to define ```eq_var``` and ```eq_num```.

Now, onto define ```eq_node```!
Type in, or copy-and-paste the following code-snippet:
```
record eq_node extends eq_entity {
	children

	proc init(children) {
		set this.children to children
	}
}
```
```eq_node```'s property ```children```, in the context of ```eq_uni_op``` and ```eq_bin_op```, is supposed to be an array of operands.

Type in, or copy-and-paste the following code-snippet:
```
record eq_bin_op extends eq_node {
	left
	right
	op_prec

	proc init(left, right, op_prec) {
		set this.left to goproc num_check(left)
		set this.right to goproc num_check(right)
		set this.op_prec to op_prec
		goproc init as this.base({this.left, this.right})
	}
}
```
In the above, ```eq_bin_op```'s property ```right``` represents the right operand and so forth with it's property ```left```. The property ```op_prec``` is to define operator precedence when we use, what *I* like to call *reverse shunting-yard* to print an expression.
**Note:** Before you cry out, BuT NUm_CHeCK is NOt DEFiNeD, we're gonna define it later.

Type in, or copy-and-paste the following code-snippet:
```
record eq_uni_op extends eq_node {
	operand

	proc init(operand) {
		set this.operand to goproc num_check(operand)
		goproc init as this.base({this.operand})
	}
}
```
Defining ```eq_uni_op``` is a lot simpler than defining ```eq_bin_op``` namely because unary operators only have one operand (*hence the name*), and don't require any information about operator precedence when being printed.

**Note:** While defining ```eq_bin_op``` and ```eq_uni_op``` we call the procedure ```init``` as ```this.base```. Ironically inheritance in Minima is implemented through composition. Although you can *forgo* ```this.base``` and simply put ```this``` in many instances, it is necessary when you need to call an overridden procedure or access an overridden property. Often times, at least in my humble opinion, ```this.base``` dramatically increases clarity of your code. For more information regarding to inheritance in Minima, please refer to [this wiki page](https://github.com/TheRealMichaelWang/minima). 

Alright, now it's time to implement the individual, final operator types. It is recommended that later on, you can implement *more* operators like sin, cos, and tan to solidify your understanding.

Type in, or copy-and-paste the following code-snippet:
```
record eq_op_add extends eq_bin_op {
	proc init(left, right) {
		goproc init as this.base(left, right, 0)
	}
}

record eq_op_subtract extends eq_bin_op {
	proc init(left, right) {
		goproc init as this.base(left, right, 1)
	}
}

record eq_op_multiply extends eq_bin_op {
	proc init(left, right) {
		goproc init as this.base(left, right, 2)
	}
}

record eq_op_divide extends eq_bin_op {
	proc init(left, right) {
		goproc init as this.base(left, right, 3)
	}
}

record eq_op_mod extends eq_bin_op {
	proc init(left, right) {
		goproc init as this.base(left, right, 3)
	}
}

record eq_op_pow extends eq_bin_op {
	proc init(left, right) {
		goproc init as this.base(left, right, 4)
	}
}

record eq_op_log extends eq_bin_op {
	proc init(val, base) {
		goproc init as this.base(val, base, 4)
	}
}

record eq_op_abs extends eq_uni_op {
	proc init(operand) {
		goproc init as this.base(operand)
	}
}
```
Hot damn that was a lot if you *had to type it in*. We'll you'll notice that we had to define separate constructors for each of ```eq_bin_op```'s children and ```eq_uni_op's``` children because an unique operator precedence parameter had to be passed in for all of them. Also, implementing the ```left``` and ```right``` parameters foster clarity and enforces the operand/children parameter's length.

# Operator Overloading
All these types are addable, subtractable, and so forth. And all of those records inherit ```eq_entity```. So, we're gonna implement operator overloads for ```eq_entity```. If your curious about operator overloading in Minima, go [here](https://github.com/TheRealMichaelWang/minima/wiki/Operator-Overloading). Otherwise, just copy and paste the below. 
```
record eq_entity {
	proc + (op) {
		if op_order {
			return new eq_op_add(this, op)
		}
		else {
			return new eq_op_add(op, this)
		}
	}

	proc - (op) {
		if op_order {
			return new eq_op_subtract(this, op)
		}
		else {
			return new eq_op_subtract(op, this)
		}
	}

	proc * (op) {
		if op_order {
			return new eq_op_multiply(this, op)
		}
		else {
			return new eq_op_multiply(op, this)
		}
	}

	proc / (op) {
		if op_order {
			return new eq_op_divide(this, op)
		}
		else {
			return new eq_op_divide(op, this)
		}
	}

	proc % (op) {
		if op_order {
			return new eq_op_mod(this, op)
		}
		else {
			return new eq_op_mod(op, this)
		}
	}

	proc ^ (op) {
		if op_order {
			return new eq_op_pow(this, op)
		}
		else {
			return new eq_op_pow(op, this)
		}
	}

	proc - {
		return -1 * this
	}
}
```

## Printing an Expression Tree
Before we get started, create another folder in the ```symbol``` folder called ```print.txt``` and open it. Aight, let's jump into implementing print's for ```eq_var``` and ```eq_num```. Since they both share the same parent, ```eq_leaf``` all we need to do is implement a print for ```eq_leaf```.

Type in, or copy-and-paste the following code-snippet:
```
record eq_leaf {
	proc print {
		extern print(this.obj)
	}
}
```
Notice how we only print the property ```obj```. Well that's because they share the same parent, ```eq_leaf```, and both call the same base-record initializer.

Now, onto printing binary operators

We won't implement a ```print``` procedure, but we will implement ```print_left``` and ```print_right``` and a basic assumption that ```eq_bin_op```'s children implement a print with an argument that takes in a *minimum operator precedence*.

Type in, or copy-and-paste the following code-snippet:
```
record eq_bin_op {
	proc print_child(child) {
		if extern implements(child, #eq_bin_op) {
			goproc print as child(this.op_prec)
		}
		else {
			goproc print as child
		}
	}

	proc print_left(op_prec) {
		if this.op_prec < op_prec {
			extern print('(')
		}
		goproc print_child as this(this.left)
	}

	proc print_right(op_prec) {
		goproc print_child as this(this.right)
		if this.op_prec < op_prec {
			extern print(')')
		}
	}

	proc print {
		goproc print as this(0)
	}
}
```
We can discern from the above that while, ```eq_bin_op``` does not implement a print procedure (the one that actually prints output and takes in an minimum precedence argument), it implements a few utility methods to do so:
- ```print_child``` checks if an operand is a ```eq_bin_op```. If it is, it attaches a minimum precedence, which is the *current operator precedence*.
- ```print_right``` and ```print_left``` call ```print_child``` on their respective operands. They also encapsulate the output in parenthesis if the current operator precedence is less than the minimum precedence. This is what I mean earlier when I referred to *reverse shunting-yard*.

Type in, or copy-and-paste the following code-snippet:
```
record eq_op_add {
	proc print(op_prec) {
		goproc print_left as this(op_prec)
		extern print(" + ")
		goproc print_right as this(op_prec)
	}
}

record eq_op_subtract {
	proc print(op_prec) {
		goproc print_left as this(op_prec)
		extern print(" - ")
		goproc print_right as this(op_prec)
	}
}

record eq_op_multiply {
	proc print(op_prec) {
		if this.left == -1 {
			extern print('-')
			goproc print as this.right
		}
		elif this.right == -1 {
			extern print('-')
			goproc print as this.left
		}
		else {
			goproc print_left as this(op_prec)
			extern print(" * ")
			goproc print_right as this(op_prec)
		}
	}
}

record eq_op_divide {
	proc print(op_prec) {
		goproc print_left as this(op_prec)
		extern print(" / ")
		goproc print_right as this(op_prec)
	}
}

record eq_op_mod {
	proc print(op_prec) {
		goproc print_left as this(op_prec)
		extern print(" % ")
		goproc print_right as this(op_prec)
	}
}

record eq_op_pow {
	proc print(op_prec) {
		goproc print_left as this(op_prec)
		extern print(" ^ ")
		goproc print_right as this(op_prec)
	}
}

record eq_op_log {
	proc print(op_prec) {
		extern print("log(")
		goproc print as this.left
		extern print(", ")
		goproc print as this.right
		extern print(')')
	}
}

record eq_op_abs {
	proc print {
		extern print("abs(")
		goproc print as this.operand
		extern print(')')
	}
}
```

Ultimately the reason why we're implementing separately procedures for each type of binary operator and unary operator is because they are each outputted slightly differently. One would assume that binary operators are always outputted somewhat along the lines of ```left-operand operator right-operand```. For example, the logarithm operator wouldn't come out as ```a log b```. Rather it would be outputted as ```log(a, b)```. Just keep in mind that there are enough notable exceptions to warrant a separate implementations for each operator type.

## Utility Procedures
Remember the ```num_check``` procedure we have yet to define? Because Minima doesn't support implicit type conversion, we have to check we've got to write our own procedure that converts primitive numericals into ```eq_num```.  Create a file inside ```symbol```, and name it ```util.txt```

Type in, or copy-and-paste the following code-snippet:
```
proc num_check(num) {
	if extern typeof(num) == extern typeof(0) {
		return new eq_num(num)
	}
	return num
}

proc log(val, base) {
	return new eq_op_log(val, base)
}

proc log(val) {
	return new eq_op_log(val, new eq_var("e"))
}

proc abs(val) {
	return new eq_op_abs(val)
}
```
You'll notice we added a little more than the ```num_check``` procedure. We've also added a few more utility procedures for ease-of-use.

```Let's try it out!```
Currently, we've implemented enough code to successfully create expressions and print them. However, we should create a wrapper file to link all our dependencies together. Go back up to ```mycalc``` and create a file called ```symbol.min```. 

Type in, or copy-and-paste the following code-snippet:
```
include "symbol/util.txt"
include "symbol/core.txt"
include "symbol/print.txt"
```
And tada! Now open up ```minima.exe```. You should see the default REPL pop up. Now inside that repl type in...
```
include "symbol.min"
dump
```
You should see a dump of bytecode. It may be daunting to the novice, but let's take a moment to appreciate how that *entire* program gets compiled into a 7,301 bytes. A new error reporting system is currently in the works, but keep in mind folks, that this is what you'll have to examine when debugging a Minima runtime error.

Now onto the symbolic math stuffs
Type in the following into the REPL:
```
set x to new eq_var("x")
set expr to x^2 + 2*x + 1
goproc print as expr
```
Tada! It works!

## Derivatives
Oh boy, this is definitely going to be an interesting topic. If you aren't familiar with calculus, just read up real quick about derivatives from wikipedia and [math is fun](https://www.mathsisfun.com/calculus/derivatives-rules.html). Keep in mind that a true non-virgin 10xer would already be in AIME, and thereby not need to read the above references. In all honesty, if you don't feel like implementing derivatives, skip it. Come back after you've taken calculus, cause this stuff is *pretty useless* if you don't understand it.

Alrighty, so let's establish a few relationships about derivatives. Keep in mind that a is the left operand and b is the right operand
| Operand | Relationship |
| --- | --- |
| addition | a' + b' |
| subtraction | a' - b' |
| multiplication | (a' * b) + (b' * a) |
| division | ((a' * b) + (b' * a)) / b^2 |
| modulous (%, not abs) | (a / b) * b' |
| power/exp | a ^ b * (a' * b / a + log(a) * b') |
| logarithm | (a' / a * log(b) - log(a) *  b' / b) / log(b) ^ 2 |

And keep in mind that were deriving relatively to a variable, like x. If you need a refresher, the derivative of x relatively to x is 1. If the variable is not x or it's a numerical value, the derivative is 0.

Alright enough of that math BS, let's jump into coding. Create another file in ```symbol``` called ```derive.txt``` and open it. Since we can establish rules between each binary operator, we can recursively compute the derivative. 

Type in, or copy-and-paste the following code-snippet:
```
record eq_var {
	proc derive(var) {
		return new eq_num(this.obj == var)
	}
}

record eq_num {
	proc derive(var) {
		return new eq_num(0)
	}
}

record eq_op_add {
	proc derive(var) {
		return goproc derive as this.left(var) + goproc derive as this.right(var)
	}
}

record eq_op_subtract {
	proc derive(var) {
		return goproc derive as this.left(var) - goproc derive as this.right(var)
	}
}

record eq_op_multiply {
	proc derive(var) {
		return (goproc derive as this.left(var) * this.right) + 
			(goproc derive as this.right(var) * this.left)
	}
}

record eq_op_divide {
	proc derive(var) {
		return ((goproc derive as this.left(var) * this.right) + 
			(goproc derive as this.right(var) * this.left)) /
			(this.right ^ 2)
	}
}

record eq_op_mod {
	proc derive(var) {
		return goproc derive as this.left(var) - 
			(this.left / this.right) * goproc derive as this.right(var)
	}
}

record eq_op_pow {
	proc derive(var) {
		if extern typeof(this.right) == extern typeof(#eq_num) {
			return this.right * this.left ^ (this.right - 1) * goproc derive as this.left(var)
		}
		elif extern typeof(this.left) == extern typeof(#eq_num) {
			return this.right ^ this.left * goproc log(this.left) * goproc derive as this.right(var) 
		}
		return this.left ^ this.right * (goproc derive as this.left(var) * this.right / this.left + goproc log(this.left) * goproc derive as this.right(var))
	}
}

record eq_op_log {
	proc derive(var) {
		return (goproc derive as this.left(var) / this.left * goproc log(this.right) - 
			goproc log(this.left) * goproc derive as this.right(var) / this.right) /
			(goproc log(this.right) ^ 2)
	}
}

record eq_op_abs {
	rem 	Signum of abs is always 1
	proc derive(var) {
		return goproc derive as this.operand(var)
	}
}
```

# Simplification
