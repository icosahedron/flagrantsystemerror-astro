---
title: "Lean Roguelike (Part 4)"
pubDate: 2026-11-06
updatedDate: 2026-12-22
description: "This article is not a monad tutorial. Rather, I show how the terminal system within this roguelike so far is implemented using a free monad."
public: true
notionLastEdited: "2026-12-22T05:10:54.430000+00:00"
heroImage: "/images/covers/11846dc60185.jpg"
heroImagePosition: 0.5
---
## Free Monads, or How to Do Nothing Until You Have To

This article is not a monad tutorial. Rather, I show how the terminal system within this roguelike (so far) is implemented using a free monad.

:::callout{icon="🧑‍💻"}

This series is not a tutorial per se. It’s an exposition on what I did to write a roguelike in Lean. As such, the code listings here are not complete. The completed code is available at [lean-rogue](https://codeberg.org/icosahedron/lean-rogue).

:::

## The Free Monad

Here is the Free monad[^comment-1] we’re using.

```haskell
namespace Free

inductive Free (F : Type → Type) (α : Type) where
  | pure : α → Free F α
  | bind {β : Type} (op : F β) (next : β → Free F α) : Free F α

def bindFree : Free F α → (α → Free F β) → Free F β
  | .pure x, f => f x
  | .bind op next, f =>
      .bind op (fun x => bindFree (next x) f)

instance : Monad (Free F) where
  pure := Free.pure
  bind := bindFree

def liftF (op : F α) : Free F α :=
  .bind op Free.pure

end Free
```

We won't go through this implementation in detail. It's enough to know that Free is an instance of the Monad typeclass, and that it's the plumbing that connects the steps together.

## Terminal DSL

The DSL for our terminal so far is small. It’s represented as an inductive type (similar to a tagged union or enum in other languages), wrapped by a small API that returns each command as a value from that inductive type.

```haskell
inductive TerminalOp : Type → Type where
  | enterTerminal : TerminalOp (Except String Unit)
  | restoreTerminal : TerminalOp Unit
  | write : String → TerminalOp Unit
  | flush : TerminalOp Unit
  | nextEvent : TerminalOp TerminalEvent
  | tryNextEvent : TerminalOp TerminalEvent

abbrev TerminalM := Free.Free TerminalOp

def write (text : String) : TerminalM Unit :=
  Free.liftF (.write text)

def tryNextEvent : TerminalM TerminalEvent :=
  Free.liftF .tryNextEvent

def nextEvent : TerminalM TerminalEvent := 
  Free.liftF .nextEvent
  
def flush : TerminalM Unit :=
  Free.liftF .flush

def enterTerminal : TerminalM (Except String Unit) :=
  Free.liftF .enterTerminal

def restoreTerminal : TerminalM Unit :=
  Free.liftF .restoreTerminal
```

How ***do*** we use this API and how ***do*** we make it readable in a functional language?

## Do Notation

This is the test function I’m using to test the terminal so far. It resembles an imperative function.

```haskell
def TermTest (greeting : String) : TerminalM Unit := do
  let _ ← enterTerminal
  write greeting
  let x ← nextEvent
  let _ ← restoreTerminal
  match x with 
  | .none => write "read: .none"
  | .key k => write s!"read: {k.code}"
  | .resize _ => write "read: resize"
  pure ()
```

You can see that the function looks imperative, and that the block begins with the keyword `do`.

In Lean and Haskell, `do` notation, as it’s called, provides a convenient way to express monadic[^comment-2] code as imperative-looking code.

However, it doesn’t *execute* as imperative code. Instead, `do` notation is a DSL that translates a function using a Free monad into a chain of nested functions. Below is a translated version of `TermTest`.

```haskell
def TermTest (greeting : String) : TerminalM Unit :=
  enterTerminal >>= 
    fun _ => write greeting >>= 
      fun (_ : PUnit) => nextEvent >>= 
        fun x => restoreTerminal >>= 
          fun _ => (match x with
                    | .none     => write "read: .none"
                    | .key k    => write s!"read: {k.code}"
                    | .resize _ => write "read: resize") >>= 
            fun (_ : PUnit) => pure ()
```

The `>>=` operator is “bind”, which you may have read about in actual monad tutorials. Conceptually rearranged[^comment-3], it can look as follows (ignore that the f*n* variables are used before declared).

```haskell
def TermTest (greeting : String) : TerminalM Unit :=
  f1 := fun _ => write greeting >>= f2
  f2 := fun _ => nextEvent >>= f3
  f3 := fun x => restoreTerminal >>= f4
  f4 := fun _ => (match x with
                  | .none     => write "read: .none"
                  | .key k    => write s!"read: {k.code}"
                  | .resize _ => write "read: resize") >>= f5
  f5 := fun _ => pure ()
  enterTerminal >>= f1 -- this becomes `bind enterTerminal f1`
```

The last line then ultimately calls  `bind enterTerminal f1`, where `enterTerminal` is

```haskell
def enterTerminal : TerminalM (Except String Unit) :=
  Free.liftF .enterTerminal
```

and through the magic of typeclasses and other functional thaumaturgy, it turns into this data structure[^comment-4]. 

```haskell
Free.bind (op := TerminalOp.enterTerminal) (next := f1)
```

As a data structure, it is inert. To do something with it, we need an interpreter.

## Interpreters

Where is this interpreter, you ask?  We need to define it. And with the free monad being a data structure, we can define whatever interpreter we want.

Why is it called a “free” monad? What makes a free monad different from other monads? My thought was that the free monad was so named because it didn’t have a defined implementation, and that’s not far from the mark. It’s “free” because it doesn’t add anything beyond the monad interface. There’s an actual explanation from [category theory](https://serokell.io/blog/introduction-to-free-monads), which I’ll leave as an exercise for the reader.

In a more practical sense, free monads are the functional equivalent of the [Interpreter](https://en.wikipedia.org/wiki/Interpreter_pattern) pattern from object-oriented programming.

### Tracing Interpreter

Let’s write a tracing interpreter first to show how interpretation can work.

```haskell
def showEvent : TerminalEvent → String
  | .none     => ".none"
  | .key k    => s!".key {k.code}"
  | .resize _ => ".resize"

def trace : List TerminalEvent → TerminalM Unit → List String
  | _, .pure _ => ["pure ()"]
  | events, .bind op next =>
    match op, events with
    | .enterTerminal,   evs     => "enterTerminal"            :: trace evs (next (.ok ()))
    | .restoreTerminal, evs     => "restoreTerminal"          :: trace evs (next ())
    | .write text,      evs     => s!"write {text.quote}"     :: trace evs (next ())
    | .flush,           evs     => "flush"                    :: trace evs (next ())
    | .nextEvent,       e :: evs => s!"nextEvent ⇒ {showEvent e}" :: trace evs (next e)
    | .nextEvent,       []      => ["nextEvent ⇒ (script ran out)"]
    | .tryNextEvent,    e :: evs => s!"tryNextEvent ⇒ {showEvent e}" :: trace evs (next e)
    | .tryNextEvent,    []      => "tryNextEvent ⇒ .none"     :: trace [] (next .none)
```

When run against `TermTest` as `IO.println (trace [(mkKeyEvent 65 0)] (TermTest "Hello, world"))`, we see the output as

```haskell
[enterTerminal, write "Hello, world", nextEvent ⇒ .key A, restoreTerminal, write "read: A", pure ()]
```

Referring back to the `TermTest` function above, we can see how each call follows. We furnish the “input” via the list that is read, and we see its simulated input in the return value from `nextEvent` and its output[^comment-5] in `write`.

### Interpreter Using IO

To interface with the terminal proper, we’ll use the IO monad.

Here is our interpreter:

```haskell
def run (m : TerminalM Unit) : IO (Except String Unit) :=
  match m with
  | .pure _ => pure (.ok ())
  | .bind op next =>
      match op with
      | .enterTerminal => do
          let result ← terminalEnter
          match result with
          | .ok _ =>  run (next result)
          | .error msg => do
              terminalRestore
              return .error s!"Error entering terminal: {msg}"
      | .restoreTerminal => do
          terminalRestore
          run (next ())
      | .write text => do
          IO.println text
          run (next ())
      | .flush => do
          (← IO.getStdout).flush
          run (next ())
      | .nextEvent => do
          let result ← terminalNextEvent
          match result with
          | .ok event => run (next event)
          | .error msg => do
              terminalRestore
              return .error s!"Error reading from terminal: {msg}"
      | .tryNextEvent => do
          let result ← terminalTryNextEvent
          match result with
          | .ok event => run (next event)
          | .error msg => do
              terminalRestore
              return .error s!"Error reading from terminal: {msg}"
```

And to use it, we just call `run (TermTest "Hello, world")`, just as we did with the tracing interpreter. We don’t need to furnish the input this time, since we will be reading it from the actual terminal.

(You can see this in action in the recording made in [Part 3.](https://flagrantsystemerror.com/lean-roguelike-part-3/))

Hopefully we’re starting to see how this works. The `TermTest` function returns the head of a chain, where each following link is a continuation that is a `Free` node with an inner `TerminalOp` value whose `op` is dispatched to the real terminal API by the matches.

And how is the interpreter invoked? In the `main` function.

```haskell
def main : IO Unit := do
  let prog := TermTest "Hello, world"
  IO.println (trace [(mkKeyEvent 65 0)] prog)
  let result ← run prog
  match result with
  | .ok () => IO.println "Done"
  | .error msg => IO.eprintln msg
```

Simply enough, the `run` function is called with the value produced by `TermTest`. The data feeds right into the interpreter, though it doesn’t have to.

Let’s trace a bit through the execution of the flow returned by `TermTest`.

`run` is just two levels of matches. The first level is for the `Free` data structure, simply matching on `pure` and `bind`. `pure` returns from the function, signaling the end of the traversal. `bind` leads to the match that does the actual dispatch to the work.

In each branch of `bind`, it matches with the `op`, that is the data member that matches `TerminalOp`, and `next`, which is the next function to run.

### Iteration 1

The first iteration will match on `.bind`, with `op` set to `.enterTerminal`, and `next` is set to the function to call next.

1. The `op` matches on the first branch, and enters a `do` block.

2. The call to `terminalEnter` is a real function in C, as described in the previous article.

3. Its result is lifted out of the `IO` monad with the `<-` arrow.

4. If the result is `.error`, the branch calls `terminalRestore` and returns an error (as a string).

5. If the result is `.ok`, the function in `next` is called, which just returns the rest of the chain. Then `run` is recursively called with this rest.

### Iteration 2

On this iteration, we see that the top level match chooses `.bind` again, and that `op` is `.write "Hello, world"`, with `next` again being assigned the next function in the chain.

1. `op` matches on `.write text`, with `text` being assigned the greeting passed in to `TermTest`.

2. Again, the `do` block enters and the `IO.print` function is called to print `text`.

3. Since `IO.print` returns unit, `next` is called with the unit `()` to return the rest of the chain. `run` is again recursively called to continue the application.

And the process continues until `pure` is reached at the end of the chain. (Lean does tail call optimization to avoid running out of stack space.)

## Conclusion

We haven’t explained what a free monad is. Instead, we showed how it could be used, that is, show that a function that returns a free monad[^comment-6] isn’t really doing anything, only returning the description of what should be done. It’s not until the free monad is passed to an interpreter that the actual effects take place.

Next we will flesh out the terminal library a bit more to handle input and window resizing.

:::callout{icon="🤖"}

This article and code were authored by me, with images, proofreading and editorial suggestions by AI.

:::

[^comment-1]: This is the "freer" (or operational) encoding of the free monad. The classic definition, Free f α = pure α | free (f (Free f α)), needs f to be a Functor, something we avoid by having `next` hold the following continuation.
[^comment-2]: Monadic means code that uses a monad in its return value, such as `IO String`.
[^comment-3]: Savvy readers may have noticed that `x` is passed as a parameter to f3, but used in f4, which wouldn’t work in this arrangement, and that’s why the lambdas are nested.
[^comment-4]: This is a simplification. You can see the real version using `#reduce`.
[^comment-5]: The C layer returns characters as 32 bit integers to handle UTF-8, but changes these into Lean Char values, so 65 becomes ‘A’.
[^comment-6]: Technically it’s returning a “monadic computation”. Monad is a type constructor, not a type.
