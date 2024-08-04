Colleciton of links, gotchas and simple notes on C++.

# Rules of Thumb
## Constructor, destructor, copy, and move (Tour of C++, 3rd Ed, Chapter 6)
* Not logically separate. Must define them as a matched set or suffer logical/performance problems.
* If there is a destructor that performs a nontrivial task (e.g. deallocation, lock release), the class is likely to need the full complement of functions:
```
class X{
  X(); // default constructor
  X(const X&); // copy constructor
  X(X&&); // move constructor
  X& operator=(const X&); // copy assignment: clean up target and copy
  X& operator=(X&&); // move assignment: clean up target and move
  ~X(); // destructor: clean up
}
```
* When a class has a *pointer* member, it is usually a good idea to be explicit about copy and m ove operations.
* **The rule of zero**: either (i) define all of the essential operations, or (ii) none.
* If a class has a destructor, it is a strong hint that the default (memberwise) copy semantics is wrong. 
* hand-in-hand:
  * copy constructor and copy assignment
  * move constructor and move assignement

## Avoid copying: in function pass and return
* Pass by reference
* Return:
  * cannot return a reference to a local object.
  * implement the *move constructor*

## containers, algorithms and iterators
* Iterators separate algorithms and containers.
* An algorithm operates on its data through iterators and knows nothing about the container.
* A container knows nothing about the algorithms operating on its elements. It supplies iterators.
* Iterators separate between data storage and algorithm, leading to general and flexible software design.

## std
* standard-library containers and `string` have **fast** move operations!
* Use **vector**. Between `vector` and `list`: Unless you have a reason not to, use a `vector`. 


***

<h1 style="font-size: 75px">ABCs</h1>

In ABC order. Also, interview questions at the end.

# C

## cmake
* [nice read](https://medium.com/heuristics/c-application-development-part-2-cmakelists-txt-e415b5b387dc)
* [install recent version](https://askubuntu.com/a/1157132)


## ceres
* [repo](https://ceres-solver.googlesource.com/ceres-solver/+/master/examples), [their tutorial](http://ceres-solver.org/installation.html#using-ceres-with-cmake)
* [simple set-up](https://towardsdatascience.com/how-to-create-a-c-project-using-ceres-solver-f3d67c8044f3): outdated but helpful. 

## constants

According to Stroustrup:
* `const`: "I promise not to change this value." The value can be calculated at **run** time.
* `constexpr`: To be evaluated at **compile** time.

## const before or after?

For example, 
```
char *const cp;  // const pointer to a char
char const* pc;  // pointer to a const char
const char* pc2; // pointer to a const char, or pointer to a char const
```
* So, `pc` and `pc2` are the same. 
* `pc2` is what used in Stroustrup's book. 

Similarly, the following two are the same, and `rc2` is Stroustrup's.
```
char const& rc;  // reference to a const char
const char& rc2; // reference to a const char, or reference to a char const
```
## const: overrides

Two versions of `[]`:
```
T& operator[](int i); // for non-const Vectors
const T& operator[](int i) const; // for const Vectors
```
But,
* The second one does not add much value. 
* With the first one only, one can still do something like `const T& a = V[2]`. Then, one cannot modify a.

## constructors

### Object Value return
When an object is returned from a function:
* The move constructor is called.
* In the absence of move constructor, the copy constructor is used.
* **BUT**, the compiler often optimises the copy and move constructors, or *elide the copy*. This is called *elision*. This makes the debugging behave unexpectedly.
* To disable the elision (with `gcc`), `g++ -fno-elide-constructors your_code.cpp -o your_executable`.


# I

## iterators

* Loop, iterator, ragne-for: The followings are doing the same thing:
  * for loop
    ```c++
    for (size_t i=0; i!=c.size(); ++i)
    {
      c[i] = 0;
    }
    ```
  * using the iterator: 
    ```c++
    for (auto p=c.begin(); p!=c.end(); ++p)
    {
      *p = 0;
    }
    ```
    where
    * `c.begin()`: iterator pointing the first element of `c`
    * `c.end()`: iterator pointing  one-beyond-the-last element of `c`
  * range: 
    ```c++
    for(auto& x: c)
      x = 0;
    ```

* If I don't want to change the iterms and avoid making copies, use `auto const &` or `const auto& val`:
  ```c++
  for (const auto &i: vec){
  ...
  }
  ```

# O

## overloading
* as member function: `=`, `->`, `()`, `[]` (e.g. `Matrix& operator=(const Matrix &a);`)
* as standalone: `+`, `-`, etc (most operators)

# R

## `&&`
* rvalue refernce.
* rvalue: a value that you can't assign to (e.g. an integer returned by a function call.)
* rvalue reference is a reference to something that *nobody else* can assign to, so we can safely *steal* its value.


## references

* References cannot be left as uninitialised.
```
int& y; # this is a compile-time error.
```
* Can return a reference if the value it references remains to exist after the function call.
```
class Vector{
double& operator[](int i) { return elem[i]; }
double* elem;}
```

# T

## template

* `template<typename T>` is the same as `template<class T>` (in older code)