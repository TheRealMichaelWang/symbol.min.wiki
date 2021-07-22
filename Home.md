# Write a Symbolic Math Library in Minima!
  Programming a calculator is a ritual that *every* programmer has undertaken. It's a coming-of-age of sorts, and one history might have an explanation for: Computers, from their very inception, we designed for this exact purpose. With less than a month before the dreaded end of summer vacation, I had thought it would be very useful, *or at the very least, super interesting* to utilize a symbolic math library in mat class.

  Throughout the duration of this article, you will create a calculator - however, unlike a gaggle of plebeian script kiddies, our calculator will be able to support:
  - derivatives
  - expression simplification and comparison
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


