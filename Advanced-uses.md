# Accessing the sentence object linked to the executing method
The `Sentence` object has many properties very useful for the executing method: language, id, description, ...  
To access it, simply add a Sentence parameters to your method.

### Example
```csharp
// This
void Hello(string person) { }
// Becomes this
void Hello(Sentence sentence, string person) { }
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

When using generics, no need to worry about `Answer.Returns`: the return type of the async method is given, instead of `Task<>`.

# Generics
## With `Engine.Ask<T>()`
Ask() will be executed, but will only search methods with a return type of `T` (or `Task<T>`, if it is async).
## With `Answer.Call<T>()`, `Answer.CallAsync<T>()`
The method will execute and automatically convert `object` to `T`. If `Answer.Returns` is different than `typeof(T)`, though, an `InvalidCastException` exception will be thrown.

# Multiple languages
When using multiple languages, here are the things that change:  
`Engine.Ask`, `Engine.Suggest` and `Engine.Format` have two arguments: the input, and the language.

# Converters
By default, only strings are passed as parameters in a Sentence Method.  
The ``ConverterAttribute`` attribute allows you to convert to something else than a string, and thus pass parameters such as integers, doubles, dates...
```csharp
// Automatically convert; supports int, double and string integers (such as "five hundred and thirty-one")
public static void Command([Converter]int i) { }
// Manually convert, using the static method Albion.Converters.Number(string)
public static void Command([Converter("Number")]int i) { }
// Manually convert, using the static method ExampleClass.ExampleMethod(string)
public static void Command([Converter("ExampleMethod", Converter = typeof(ExampleClass))] int i) { }
```

# Format
If you wish to show every sentence supported by the `Engine`, use `Format`. This method returns an array of strings formatted like this:
```csharp
String.Format(format, template, returnType, sentenceId, description, parameters);
```

### Example
```csharp
Engine.Format("'{0}' ({3}) returns '{1}'.");
// 'hello {person}' (Greets somebody) returns 'String'.
```

# Suggest
For a given input, suggest full sentences. Most of the time, only one property will be used: `Suggestion.Result`.  
This array **always** has **3** elements: the string before the match, the match, the string after the match.

### Example
With the sentences "Hello {world}" (hw) and "What the hell" (wth), here's what's suggested for the input "he":
```csharp
hw.Result  = [ "", "He", "llo [String]" ]
wth.Result = [ "What the ", "he", "ll" ]
```
This is very simple to use. By example, if you want to render suggestions in HTML:
```csharp
StringBuilder sb = new StringBuilder();

foreach (Suggestion s in engine.Suggest("", "en-US"))
    sb.Append("<span>{0}<b>{1}</b>{2}</span><br/>", s.Result);

return sb.ToString();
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