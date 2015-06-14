# Using attributes
## Extension
```csharp
[Extension]
public static class Commands { }

[Extension("en-US")]
```
### Named parameters:
string **ID:** In ```Anwser.ExtensionID```  
string **Lang:** Of format "en-US," sets every method's default language.

## Sentence
```csharp
[Sentence("Hello {world}")]
public static void Command(string world) { }
```

### Named parameters:
string **ID:** In ```Answer.ID```  
string **Description:** In ```Suggestion.Description```  
string **Language:** Of format "en-US," overrides the default (extension's) language.

## Converter
*By default, only strings are passed as parameters in a Sentence Method.*  
*Converter allows you to convert to something else than a string, and thus pass parameters such as integers, doubles, dates...*
```csharp
// Automatically convert; supports int, double and string integers
public static void Command([Converter]int i) { }
// Manually convert
public static void Command([Converter("Number")]int i) { }
```

### Auto - *[Converter]*
Attempts to convert using ```Albion.Converters.Auto(string)```

### Manual - *[Convert(string MethodName)]*
Attempts to convert using ```Albion.Converters.<s>```  
Currently, only a few methods are included in Albion.Converters:
- TimeSpan In(string)
- int Number(string)
- string Number(int)

### Named parameters
Type **Converter:** When manually converting, uses ```<Converter>.<MethodName>()``` instead of ```Albion.Converters.<MethodName>()```