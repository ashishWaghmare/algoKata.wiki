
## Functional Interface

### Before Java 8
1. Comparable
1. Callable > Executer Service 
1. Comparater
1. Runnable 

### After Java 8

1. Supplier   None -> T
1. Consumer   T-> none
1. UnaryOperator  T ->T
1. BinaryOpreator T, T -> T
1. Function   S -> T
1. Predicate    T-> Boolean

### Primitives

  X= Int /Long /Double

1. XSupplier   None -> X
1. XConsumer   X-> none
1. XUnaryOperator  X ->X
1. XBinaryOpreator X, X -> X
1. XPredicate    X-> Boolean

e.g.,
1. IntBinaryOperator, LongBinaryOperator

## Streams

Arrats.stream(emps).filter().map.sorter().forEach()

Ordered vs Unordered

Collection >  Iterators > Stream
Collection :: parallelStream
Strema:: parallel

| add |iterate  |   internal iteration |
|remove|-|-|
search|-|-|
iterate|-|-|

### Operations
Build 
Inetermdiate
Terminate

Monads


## Passing behavior around

### Lambda
Lambda needs a functional interface to work

### Reference
Method reference 