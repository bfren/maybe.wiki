## Contents
* [[Home]]
* **Some and None**
* [[Chains]]
* [[Map]]
* [[Bind]]

## `Some<T>(T) -> Maybe<T>`

To lift a value into the world of `Maybe<T>` the main functions we use are all called **Some**.

The following snippets all do the same thing, which is wrap a value in `Some<T>` (you should be able to run this code in C# interactive):

```csharp
int number = 42;

// use a pure function to return a value as an Maybe<T>
Maybe<int> option = F.Some(number);

// use implicit operator - which calls F.Some()
Maybe<int> option = number;

// use an extension method (from MaybeF.Extensions) - which calls F.Some()
Maybe<int> option = number.Some();
```

In each case the variable `option` is of type `Maybe<int>`, but specifically `Some<int>`, which means you can do the following:

```csharp
if (option.IsSome(out var number))
{
    Console.Write("The answer to the question is '{0}'.", number);
}

// The answer to the question is '42'.
```

This is nice and simple, but what if your value comes from another function? Wouldn't it be nice if you could pass a `Func<T>` instead of a `T`, and wouldn't it be nice if it caught any exceptions for you, so don't have to wrap it in a `try..catch` block?

Yes, it would.

But first, we need to explore how we return `None<T>`

## `None<T>(IReason) -> Maybe<T>`

Where `Some<T>` wraps a value, `None<T>` is a null-safe way of representing no value, with a helpful reason _why_ there is no value: some input was invalid, an exception occurred, and so on. Note that **we **_**always**_** need to give a reason for a `None<T>`** - another key principle in the world of `Maybe<T>`.

Let's dive right in!

```csharp
var none = Divide(42, 0);
if (none.IsNone(out var reason))
{
    Console.WriteLine("Something went wrong: {0}.", reason);
}

var some = Divide(42, 6);
if (some.IsSome(out var value))
{
    Console.WriteLine("The result is: {0}.", value);
}

// Something went wrong: YouCannotDivideByZeroMsg { }.
// The result is: 7.

Maybe<int> Divide(int x, int y)
{
    if (y == 0)
    {
        return F.None<int>(new R.YouCannotDivideByZeroReason());
    }

    return x / y;
}

public static class R
{
    public sealed record class YouCannotDivideByZeroReason : IReason { }
}
```

My pattern is for each class I write to have a `R` static class, which contains all the reasons relating to that class. My practice is to implement my Reasons as `record` types - you don't have to do that.

(If your Reason has a public parameterless constructor you can use the function `None<T, IReason>() -> Maybe<T>` to create your `None<T>`.)

`MaybeF` comes with two message interfaces: `IReason` (which has no properties or methods) and `IExceptionReason` (which has one property: the exception). We'll explore exception handling in the next section - but another way of writing the code block above would be like this:

```csharp
var none = Divide(42, 0);
if (none.IsNone(out var reason))
{
    Console.WriteLine("Something went wrong: {0}.", reason);
}

var some = Divide(42, 6);
if (some.IsSome(out var value))
{
    Console.WriteLine("The result is: {0}.", value);
}

// Something went wrong: DivisionExceptionReason { Exception = ... }.
// The result is: 7.

Maybe<int> Divide(int x, int y)
{
    try
    {
        return x / y;
    }
    catch (Exception e)
    {
        return F.None<int>(new R.DivisionExceptionReason(e));
    }
}

public static class R
{
    public sealed record class DivisionExceptionReason(Exception Exception) : IExceptionReason { }
}
```

Now we've seen `IExceptionReason` we can turn to the _other_ `Some` function, which takes a `Func<T>` instead of a `T`.

## `Some<T>(Func<T>, Handler) -> Maybe<T>`

A key principle of `Maybe<T>` is that **we always handle our exceptions**. Therefore whenever we try to 'lift' a function instead of a value into the world of `Maybe<T>`, we need to catch things that go wrong.

This is where the delegate `F.Handler` comes in, well, handy. Here is the definition of `Handler`:

```csharp
public delegate IExceptionReason Handler(Exception e);
```

It takes an `Exception` and returns an `IExceptionReason `. The handler is used by `Return<T>(Func<T>, Handler)`, which creates a `None<T>` and adds the reason message created by the handler.

So, this snippet does exactly what the `Divide(int, int) -> Maybe<int>` function did in the previous example, but without the `try..catch` block:

```csharp
int number = 42;
Maybe<int> option = Some(
    () => number / 0,
    e => new R.DivisionExceptionReason(e)
);

if (option.IsNone(out var reason))
{
    Console.Write("Failed with {0}.", reason);
}

// Failed with R.DivisionExceptionReason { Exception = ... }.

public static class R
{
    public sealed record class DivisionExceptionReason (Exception Exception) : IExceptionReason { }
}
```

## Reasons

Reasons are a simple but incredibly powerful way of describing everything that can go wrong in your system. You could have your own namespace for them all, but I prefer to define the messages right next to the class that uses them.

To realise the true power of Reasons, you need to be disciplined about _never_ reusing them (or only rarely - I reuse mine only when I have two versions of the same function, for example sync / async).

This means:

* when you log a `None<T>` with its Reason, you know exactly where the problem occurred
* if you want to provide user feedback and translations, you can have specific error messages based on where the problem occurred

The messages we've used so far have been pretty simple, but here is an example:

```csharp
public sealed record class UpdateErrorReason<T>(string Method, long Id);
```

This Reason captures various important pieces of information:

* the type `T` is the type of the entity being updated
* `Method` is the name of the update method
* `Id` is the ID of the entity being updated

Then in an `UpdateAsync()` function you could do something like this:

```csharp
return rowsAffected switch
{
    1 =>
        F.True,

    _ =>
        F.None<bool>(new R.UpdateErrorReason<TEntity>(nameof(UpdateAsync), entity.Id))
}
```

## True and False

In that last code snippet you may have `True`. That isn't a typo - there are two properties of `F.OptionF`:

* `F.True` which returns `Some<bool>` with Value `true`
* `F.False` which returns `Some<bool>` with Value `false`

They are identical to writing `F.Some(true)` and `F.Some(false)` - but I like the shorthands.

They exist because you don't want to return a `None<bool>` when something fails - you want to return a `Some<bool>` with a `false` value, so you can continue processing. This is what `F.False` is for.
