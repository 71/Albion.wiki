# Runtime-generated sentences
You can now generate your own sentences in the runtime, using `Engine.Build()`.

`Engine.Build()` takes one argument: the language. If none is given, the default language of the engine will be used. It returns a `SentenceBuilder.`

## The `SentenceBuilder` class
- No public constructor
- Only methods
- Last method to be called must be `Handler()`.

### Example
```csharp
engine.Build("en")
      .Description("Analyze user request for a specific food.")
      .Sentence("{greeting}, I'd like some {food}",
                food => food.IsType<string>().CustomExamples("bananas", "food", "vegetables"),
                greeting => greeting.IsType<string>().UseParser(new StringEnumParser("hello", "hey", "yo")))
      .Handler(o => "Alright, here's some " + o.food + " for you!")
```