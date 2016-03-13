# Getting started

## 1. The `Sentence` attribute

### ``SentenceAttribute``
This attribute **must** be set on methods used by Albion. Those methods can be static or not, async or not, but do not (yet?) accept generics. Its properties are:
- **ID**: An ID that can be later used by the [Answer](#3-the-answer) to identify the method. Default = ``""``
- **Language**: The default language for every [Sentence](#SentenceAttribute) in the extension. Default = ``null``
- **Description**: This description can be retrieved:
  1. In the [Answer](#3-the-answer)
  2. When using ``Albion.Suggest()``

This attribute can be set multiple times for the same method, essentially providing sentences for different languages.  
Most importantly, the SentenceAttribute is constructed with an array of strings of this format:  
"Hello {person}" where *person* is the name of the parameter for the specific method.  
Since I can't describe it clearly, please refer to [Examples](Examples) for basic usage examples.

## 2. The `Engine`
When using Albion, an `Engine` must be created.

### Constructor

#### ``new Engine()``
This parameterless contructor initializes the engine, and sets its default language to 'en'.
#### ``new Engine(string lang)``
This constructor initializes the engine, and sets its default language to ``lang``.

### Registering sentences

#### `Register(params Type[] types)`
Scan all given types for static methods having at least one `SentenceAttribute`.

#### `Register<T>(ref T obj)`
Scan the the `T` type for dynamic methods having at least one `SentenceAttribute`. Note that, for now, only one object can be given for each type.

## 3. The `Answer`
When calling `Engine.Ask()` and `Engine.Ask<T>()`, if a match is successful, an `Answer` will be given. If the match is not successful, `null` will be returned.

### Properties
- **Attribute**: The `SentenceAttribute` that lead to this answer.
- **IsAsync**: Whether or not the referenced method is async.
- **ReturnType**: The `Type` of the object returned by `Answer.Call()`.

## 4. The `Suggestion`
When calling `Engine.Suggest()`, an `IEnumerable<Suggestion>` will be returned. The suggestions are sorted by relevance.

### Usage
Suggestions match either a description or an actual sentence. Since many parts of a sentence can be dynamic, the dynamic parts are filled with random values. If you wish to know more about this, see [Advanced](Advanced).

Suggestions have three important properties: **Before**, **Match** and **After**. In a typical scenario, the user will print suggestions with a light font, except for the actual match which will be bold. In Markdown, you'd do this:
```csharp
String.Format("{0}**{1}**{2}", suggestion.Before, suggestion.Match, suggestion.After);
```
Note that there is no need for spaces.