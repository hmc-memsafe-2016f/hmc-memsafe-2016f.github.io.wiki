## Administrivia

During the course of the year the work will be:
 * Do a presentation with one other partner (sign ups coming out soon!).
 * All work is presentation or homeworks/projects.
 * Implement a graph API (if you really want a different project, check with
                          Alex)

Submit work via pull request.

## Programming Languages
Haskell is a well designed language with a lot of PLs theory built in.
Rust is also well deisgned, with a lot of memory management theory built in.

## Rust Stuff

Like `c/c++`, when a program is executed, `main` runs.

For any type you create, you can make it printable using `#derive(debug)` on the line before it.  Then you can print it using "debug mode".
```rust
println!("Hello {:?}", varname)
```
You can use `:#?` to print formatted (i.e. for JSON)

Recall, all variables are immutable by default. Use `mut` to declare them mutable.

### How to return
A block of code is a sequence of statements (things ending in a semicolon)
and an optional expression at the end, all enclosed by curly braces.

 * The last expression in a block, if present is the **value** of the code block, if not present the value is *unit*, written `()`.
 * This is known as implicit return if it's done from a function.
 * Everything you write in Rust is an expression or a statement.
 * If it ends in a semicolon, it's a statement (value of `()`)
 * Otherwise it's an expression

Most things can be either expressions (if no semicolon at the end) or statements (if you add a semicolon).

Assignments **cannot** be expressions, that is `val x = 3` is not a valid expression, but `val x = 3;` **is** a valid statement.

You can use pattern matching in assignments! [Read all about patterns!](https://doc.rust-lang.org/stable/book/patterns.html)

 > Style Nit: Avoid ending your function with a return statement, if it's at the end, you can just use the expression.

### Control Flow

Much of `c/c++` carries over, we'll just note the ones that are different.

No special syntax for ternary operators, the `if else` construct **is** the ternary operator, since it is an expression and thus it's result can be assigned to something.
```rust
let x = if condition { value_if_true } else { value_if_false };
```
> Rusty Tip: You don't need parens around the condition, but you need curly braces around the blocks for if and else.

In rust, for loops are iterator style:
```rust
for x in 1..n { //two dots is exclusive range, three dots is inclusive range
  // do something with div
}
```
While loops are still around!  You can replace `while true { statement; }` with `loop { statement; }`.

## Making your own types

There are various ways to generate your own types, which are treated in different ways by the compiler.

### Type Aliases
These allow you to reduce typing.
`type Quotient = {i64, i64};`
Doesn't type check any differently from a tuple of two integers.

## Tuple structures
`struct Quotient(i64, i64);`
Initialized by:
`let quo = Quotient(6,3);`
This truly **is** a new type, and would type check differently. Just syntactic
sugar for something we'll see later.  The fields are not named, just ordered.

## Record structures
```rust
struct Quotient {
    dividend: i64,
    divisor: i64, //this comma optional (allows for easily adding new members)
}
```
These fields are named, and must be named when creating an instance:
`let quo = Quotient{ dividend: 4, divisor: 5 };`

---

All the types so far have been product types (think cartesian product, because we're taking
an element from each of their constituent types).  There are also sum types. 
(Something something algebraic data types?)

## Style Things

We often make a function called `new`.  It bears some similarity to a "constructor" in `c/c++`, but
it's just a regular function that returns an instance of the type.  We can think of it as a static 
method because it doesn't take any reference to itself as an argument.
```rust
fn new(divident: i64, divisor: i64) -> Self {
  //initialize
}
```
non-static methods take `&self` as a reference (or other ways to take a reference to itself). One example
is shown below:
```rust
fn eval(&self) -> i64 {
  // eval
}
```

The rust ampersand we will talk about for now as a pointer or a reference, but we will
become more precise as time goes on.

## Enums

Using this syntax you can create a type with different *variants*. The `Option` enum is also generic over the type parameter `T`, which means for any type `T`, `Option<T>` is either a `Some(T)` or `None`.

```rust
enum Option<T> {
  Some(T),
  None
}

// you can make one like so:
let o = Option::Some(5);
```
Options are good for operations that can fail.

If you want to carry around information about the potential failure, then
use `Result<T, E>`, which is either an `Ok(T)` or an `Err(E)`.

## Higher Order Functions
These are lambda (anonymous) functions:
`|i| i / 2`
or
`|i| { i / 2 }`

If you have `x` which is an `Option<T>`, then if you have a function `f`
from `T -> U` you can do: `x.map(f);` which gives an `Option<U>`.

But perhaps you have a function `f` from `T -> Option(U)`, and you don't want to
end up with an `Option<Option<U>>` that you'd get by using `map`, then use
`and_then` (also called flatmap, since it flattens the options).
`x.and_then(f)` which will return an `Option<U>`.

## Macros

Macros end with an exclamation point.  
> I don't really understand all of this, but I copied down what we had on the slide and some of the motivation.

`try!`
Perhaps we want to read from a file, a bunch of things that might fail, and we
want to halt early before continuing computation for too long.
```rust
try!(Ok(stuff)) => stuff
try!(Err(err)) => return Err(err)
```



### More Complete Explanation

Suppose you want to write a function like:

```rust
fn process_file(file_name: String) -> Result<i64,MyError> {
   // Open file. If it fails, return the error
   // Read file. If it fails, return the error
   // Parse the contents as an integer. If it fails, return the error
   // Return the integer
}
```

At each step, you might return an error, so the function looks something like:

```rust
fn process_file(file_name: String) -> Result<i64,MyError> {
   let file = match (/* Open file */) {
      Ok(file) => file,
      Err(err) => return Err(err),,
   };
   let contents = match (/* Read file */) {
      Ok(contents) => contents,
      Err(err) => return Err(err),,
   };
   /* Parse integer */
}
```

However, we notice that a lot of the "return error or continue" code looks the same -- it has similar syntactic structure. This syntactic structure is extracted into the `try!` macro. Try is defined by:

```rust
macro_rules! try {
    ($e:expr) => (match $e {
        Ok(val) => val,
        Err(err) => return Err(err),
    });
}
```

Thus, the above can be re-written as

```rust
fn process_file(file_name: String) -> Result<i64,MyError> {
   let file = try!(/* Open file */);
   let contents = try!(/* Read file */);
   /* Parse integer */
}
```

Note: Our definition of try here is somewhat simplified. For more information, see the "Error Handling" section of the book.