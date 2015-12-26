# Getting started

## 1. The `Extension` and `Sentence` attributes
Albion uses two main elements when [subscribing](#subscribing), and both are attributes:

### ExtensionAttribute
This attribute **must** be set on classes (static or not) used by Albion. Its properties are:
- ID: An ID that can be later used by the [Answer](#3-the-answer) to identify the extension. Default = ""
- Language: The default language for every [Sentence](#SentenceAttribute) in the extension. Default = "en-US"

### SentenceAttribute
This attribute **must** be set on methods used by Albion. Those methods can be static or not, async or not, but do not (yet?) accept generics. Its properties are:
- ID: An ID that can be later used by the [Answer](#3-the-answer) to identify the method. Default = ""
- Language: The default language for every [Sentence](#SentenceAttribute) in the extension. Default = null
- Description: This description can be retrieved:
  1. In the [Answer](#3-the-answer)
  2. When using Albion.Suggest()
  3. When using Albion.Format()

This attribute can be set multiple times for the same method, essentially providing sentences for different languages.  
Most importantly, the SentenceAttribute is constructed with an array of strings of this format:  
"Hello {person}" where *person* is the name of the parameter for the specific method.  
Since I can't describe it clearly, please refer to [Examples](Examples) for basic usage examples.

## 2. The `Engine`
When using Albion, an `Engine` must be created.

### Constructor

#### ``new Engine()``
This parameterless contructor initializes the engine, and sets its default language to 'en-US'.
#### ``new Engine(string lang)``
This constructor initializes the engine, and sets its default language to `lang`.

### Subscribing


## 3. The `Answer`