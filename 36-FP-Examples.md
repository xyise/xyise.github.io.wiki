This book is very nice. The first example of FrenchDeck opened my eyes wide. Then, many many simple, powerful and awesome examples throughout. I yet to go through beyond page 600 more in detail though. 


# French Deck: a great example

````python
import collections
Card = collections.namedtuple('Card', ['rank', 'suit']

class FrenchDeck:
  ranks = [str(n) for n in range(2,11)] + list('JQKA')
  suits = 'spades diamonds clubs hearts'.split()
  
  def __init__(self):
    self._cards = [Card(rank, suit) for suit in self.suits for rank in self.ranks]
    
    
  def __len__(self):
    return len(self._cards)
  def __getitem__(self, position):
    return self._cards[position]
````


# General

* "Object-oriented programming is all about interface." (p433)
* duck typing: implement the methods that fulfil the protocol; no need to inherit from any classes (p404)
* "A is B because A behaves like B".
* think of variables as sticky notes (fig 6–1 and ex 6–2, p203) not like boxes
* `==` vs `is`: `==` (through `__eq__` method) compares the values of objects; `is` compares their identities; when comparing to a singleton (e.g. `None`) (p206, 567)

#Functions
## Parameters:
* positional to keyword-only parameters: pos, `*`, keyword, `**` (p241)
  ````
  def tag(name, *content, class_None, **attrs)
  ````
* a variable assigned (declared is not sufficient) within a function is a local variable of the function (ex 9–4 is a shocker; p311)

## Scope
* Variable assigned (declaring is not sufficient) within a function is a local variable to the function even if the first assignment is later in the function (can't find the page number)

## Special attributes & methods
`__repr__` : be unambiguous and match the source code necessary to re-create the object (p13)
`__str__` : callbed by `str()`, suitable display to end users (p13)
`__format__(format_spec)`: delegator for (i) f-string, (ii) `format()` built-in function, and (iii) `str.format()` method (p372); see here, here, here.
* augmented functions are most likely out-of-place operators (e.g. `x+=1` is equivalent to `x=x+1`) (p317)
* implement `__getitem__(self, position)` and `__len__(self)` to get all kinds of slicing through `[]` and iterating using `for`.
* `__getattr__`: invoked by the interpreter when attribute lookup fails (p410)
* `__mro__`: holds a tuple of references to the superclasses
* infix operators ( `==`, `!=`, `>`, `<`, `>=`, `<=`) calls a forward method, a reverse method, and a fallback (Table 16–2, p581)

## Built-in functions
* `id()`: useful to check whether a variable points to the same object before and after an operation (p54)
* `dir(object)` : shows a list of attributes
* `help(object)` : Python document
* `zip()`: zipper;
* transpose a matrix using `zip`: `list(zip(*a))` (p419)
* `map(function, iterable)`: mapping a function to values; returns an iterator (which is an iterable) (p233)
* map, filter, reduce:

## functools
* `partial`: freeze some arguments (p247)

# Built-in objects
## Dictionary
* use `setdefault` when inserting a key to a dictionary of list (p89)

  ````
  my_dict.setdefault(key, []).append(new_value)
  ````

* `.keys()`, `.values()`, and `.items()` return instances of classes called `dict_keys`, `dict_values`, and `dict_items`, respectively (p101)
* `TypedDict` (≥3.8, p531): e.g. `class BookDict(TypedDict):`; behaves like a dictionary; similar to `typing.NamedTuple` but different.

## Set
* empty set: `set()` not `{}`, which is an empty dict (p105)
* non-empty sets: `{1}`, `{1,2}` (p105)

## Tuples
* avoid putting mutable items in tuples (p56)
* augmented assignment (e.g. `+=`) is not an atomic operation (p56)

## List
* `[['_'] *3 for i in range(3)]` and `[['_'] * 3] * 3` are not the same (p51)
* `list_ojb.index(name)`: find the index of name

## None
* functions or methods that change an object in place should return `None`
* `None` as a default: use `Optional` (p260)
  ````
  def func(plural: Optional[str] = None) -> str:
  ````
* use `is`: `x is None`, `x is not None` (p206)

## `…`
* used in specifing the signature of a protocol (p469), e.g. 
  ````
  class Repeatable(Protocol): 
    def __mul__(self: T, repeat_count: int) -> T: ...
  ````
* `.pyi` specifies function signatures only. So, `...` for bodies

# generator/iterator/iterable/comp
* a generator is an iterator, which is an iterable (p235)
* usually, genexps (generator expressions) are lazy and comprehensions (e.g. listcomp) are eager (p??)
* genexp: `( expression )`
* listcomp: `[ expression ]`
* `yield` is amazing (p610, ex 17–5); it returns a generator;
* a beautiful example using `yield` and `yield from` (Ex 17–33, p643)

  ````python
  def tree(cls, level=0):
    yield cls._name__, level
    for sub_cls in cls.__subclasses__()
      yield from tree(sub_cls, level+1)
  def display(cls):
    for cls_name, level in tree(cls):
      indent = ' ' * 4 * level
      print(f'{indent}{cls_name})
  if __name__ == '__main__':
    display(BaseException)
  ````
* another one
  ````python
  def fibonacci():
    a, b = 0, 1
    while Ture:
      yield a
      a, b = b, a+b
  ````

# Class
## Class attributes
* not static attributes (the author does not think the latters are required)
* private attributes: use `__` as pre-fix (although this convention is debatable); this will mingle names(p384)
* monkey patching: make a function with the signiture consistent with the special function and assigne (p441)

  ````python
  def set_card(deck, position, car): ...
    FrenchDeck.__setitem__ = set_card
  ````

## Inheritance
* `isinstance` can be misleading: (p453)
  * `isinstance(obj, Hashable)` returns `True` if `obj` implements `__hash__`. But, `obj` may not be hashable if it contains unhashable items; the best way to know is to call `hash(obj)`. 
  * `isinstance(obj, Iterable)` returns `False` even if it iterable (e.g. through `__getitem__`); the best way to know the type is to call `iter(obj)`
* virtual subclass of an ABC:
  does not inherit but implements the interface of the ABC; 
  register, e.g. (p462)
  ````python
  @Tombla.register
  class TomboList(list): ...
  ````
* Python constructor does not call the noargument constructor of the superclass (not like Java) (p491). Get used to writing this pattern: 
  ````python
  def __init__(self,a,b): 
    super().__init__(a,b)
  ````
* Python 2 way to call the methds of a superclass was more complicated, for example, `super(subclass, self).__setitem__(key,value)`. Python 3 way is simply `super().__setitem__(key,value)`
* do not subclass built-in types (e.g. `dict`, `list`, `str`) while not impossible but... (p495)
* Multiple inheritance is a pain - study the nice example in p497. check `__mor__`.
* Mixin class is cool and helps multiple inheritance (cool example 14–9, p503)

## late binding
* "A basic rule of object-oriented programming: the search for methods should always start from the class of the receiver (`self`), even when the call happens inside a method implemented in a superclass." (p493)

## Generic class
* Define a subclass by passing `Generic[T]` as one of superclass (p545); When instantiating, add the type, e.g. `LottoBlower[int](rnage(1,11))`

# Type Hinting
## Many Ways to Types
* so many and confusing…
  * Duck typing: enforced only at runtime (p262)
  * Goose typing: use of ABCs for runtime type checking using isinstance() and issubclass()(p444)
  * Nominal typing: enfored statically (p262)
  * Structual typing with ABCs (p466): if it implement the methods defined in the type

## Remarks:
* Types are defined by supported operations (p261)
* Positional only and variadic parameters (p296)
  ````python
  def tag(name: str, *content: str, class_: Optional[str]=None, **attrs: str)
  ````
* Generics and TypeVar
  * Resticted TypeVar: `T = TypeVar('T', float, Decimal)` (p284)
  * Bounded TypeVar: e.g `T = TypeVar('T', bound=Hashble)` (p285)

# Character Issues
* "Best" Definition of "character" = Unicode character (p119)
* code point: identify of a character; unicode standard U+0000 to U+10FFFF; A -> U+0041
* encoding: converting from code point to bytes: `café` to `b'caf\xc3\xa9'`
* decoding: byes to code point; inverse of encoding

## TODOS
* page 600-: became quite technical..
* diffences in how comparison, negation (`not`, `-`, `~`), and, or work with native Python, numpy and pandas (p568)
* variance, invariant, …(p548)
* Tikinter (p516)

