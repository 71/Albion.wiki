## When getting suggestions, order is important!
When you use `Engine.Suggest()`, suggestions are ordered by relevance.

## ``StringEnumParser`` is your friend.
Very often, you'll want to parse a specific string, instead of anything. You can use the ``StringEnumParser`` for this.  
Here's an example.

```csharp
[Sentence("Order me some {food}")]
public void Order([Parser(typeof(StringEnumParser), new { "pizzas?", "bacon", "eggs?", "tomato(es)?" })]string food);
```

*Reminder:* The arguments after the type in `ParserAttribute` are the parameters given to the constructor.

### `StringEnumParser` constructors
#### Simple
Simply pass an array of Regex strings, as shown above.

#### Advanced
You may want to control how the match is done. You must pass three booleans, and THEN the strings. Here's what they do:  
1. Case sensitive (default: false)
2. Use Regex (default: true)
3. Trim result (default: true)