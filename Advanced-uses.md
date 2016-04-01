# Accessing the `SentenceAttribute` linked to the executing method
The `Sentence` object has many properties very useful for the executing method: language, id, description, ...  
To access it, simply add a ``SentenceAttribute`` parameters to your method.

*Note:* Its place in the parameters does not matter.

### Example
```csharp
// This..
void Hello(string person) { }
// ..becomes this
void Hello(SentenceAttribute attr, string person) { }
```

# Using `async` and `await`
You may link a sentence to an async method. Here are all the possible scenarios:
- ``CallAsync()`` with an async method: executes the given method asynchronously.
- ``Call()`` with a sync method: executes the given method synchronously.
- ``CallAsync()`` with a non-async method: executes ``Call()`` instead.
- ``Call()`` with an async method: executes ``CallAsync().GetAwaiter().GetResult()`` instead.

As you see, using the wrong method doesn't affect your code. However, if you want to make it better, use the `IsAsync` property of `Answer`:
```csharp
var result = answer.IsAsync ? await answer.CallAsync() : answer.Call();
```

When using generics, no need to worry about `Answer.ReturnType`: the return type of the async method is given, instead of `Task<>`.

# Generics

## With `Engine.Ask<T>()`
Ask() will be executed, but will only search methods with a return type of `T` (or `Task<T>`, if it is async). Furthermore, an `Answer<T>` will be returned, not containing the `Call<T>()` and `CallAsync<T>()` methods.

## With `Answer.Call<T>()`, `Answer.CallAsync<T>()`
The method will execute and automatically convert `object` to `T`. If `Answer.ReturnType` is different than `typeof(T)`, though, an `InvalidCastException` exception will be thrown.

# Multiple languages
When using multiple languages, here are the things that change:  
`Engine.Ask`, and `Engine.Suggest` have two arguments: the input, and the language.

# Custom Parsers
The ``ParserAttribute`` attribute allows you to specify a specific parser for a variable.
```csharp
// Automatically convert; supports int, double, DateTime, TimeSpan and string integers (such as "five hundred and thirty-one")
void Command(int i) { }
// Manually convert, using the parser ``ExampleParser``, which inherits `IParser`.
// The other parameters are objects passed to the constructor of the parser.
void Command([Parser(typeof(ExampleParser), "example", "constructor", "params")]int i) { }
```

# Optional parameters
Sometimes, to save space and time, you way want to use optional parameters. Well, you can.

### Example
```csharp
[Sentence("Hey {you}", "Hey")]
public static string Greet(string you = "world") 
{ 
    return "Hello " + you;
}
```
```csharp
engine.Ask("Hey Greg").Call(); // returns "Hello Greg"
engine.Ask("Hey").Call(); // returns "Hello world"
```

Yes, nullables are also supported.
```csharp
[Sentence("Remind me to {todo} in {time}", "Hey")]
public static string Greet(string todo, TimeSpan? time = null) 
{
    return time.HasValue ? "..." + time.Value : "...";
}
```

# Parsers
How does Albion work? When you ``Register`` to a class, every single sentence inside of it is converted to a `SentenceParser`. Those internal objects, through algorithms, will create `Tokens` of interface `IParser`.

Basically, every single class that extends ``IParser`` and has the attribute `Parser` can be used to parse values needed in a sentence. It is highly recommended, however, to extend `TypeParser<T>` instead: methods will be easier to implement.

When an input is given, every known `SentenceParser` will be asked if it matches, by trying to parse pieces of the input, one by one.

If every match is a success, the result is stored with a "coefficient": the coefficient is calculated based on how complex the sentence is. So, if multiple sentences match for a single input, only the most relevant will be chosen. Here is a small illustration: **Hello big {world}** > **Hello {world}** > **{Anything}**

## Adding your own parser

### ``bool TryParse(string input, out T obj)``
Attempt to parse `input` (**the whole string**). Returns true if the parsing is successful, and false otherwise. If it is successful, `obj` must contain the parsed value.

### ```IEnumerable<string> Examples```
When getting suggestions, Albion will fill empty variables with a random example of this list.

### ```int Coeff```
When getting suggestions, Albion will calculate a coefficient. The higher it is, the higher on the list the suggestion appears. By example, a string will always be parsed, and thus will have a small coeff (of 1). However, `int`s are harder to parse and more specific; by consequence, they have a bigger coeff (100).

### Example: a simple `int` parser
```csharp
[Parser]
public class IntParser : TypeParser<int>
{
    public override int Coeff { get { return 1; } }
    public override IEnumerable<string> Examples
    {
        get
        {
            yield return "21";
            yield return "1999";
        }
    }

    protected override bool TryParse(string input, out int obj)
    {
        object o;
        if (int.TryParse(s, out o))
        {
            obj = o;
            return true;
        }
        else
        {
            return false;
        }
    }
}
```