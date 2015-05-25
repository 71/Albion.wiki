# Creating an extension
## Extension class
```csharp
[Extension(ID = "a")]
public static class Commands { }
```
## Sentence method
```csharp
// In a static class with an Extension Attribute
[Sentence("Count from {one} to {two}")]
public static string Count([AConvert]int one, [AConvert]int two) { }
```

# Using the engine
## Create it
```csharp
V2 v2 = new Albion.V2("en-US");
```
## Add extensions
```csharp
v2.Subscribe( typeof(Commands), ... );
```
## Asking for an Answer
```csharp
A2 answer = v2.Ask("Count from ten to a hundred and twenty-nine.");
```
## Using the Answer
```csharp
string result;
if (answer.Failed) throw answer.Error;
else result = answer.Call();
```
## (Optional: Add extensions from PCL)
*Warning: only a few devices can do that.*
```csharp
public static void AddExtensionsFromFiles(this Albion.V2 engine, params string[] paths)
{
    foreach (string path in paths)
    {
        Assembly a = Assembly.LoadFrom(path);
        foreach (Type t in a.GetTypes())
            if (t.IsClass && t.GetCustomAttribute(typeof(ExtensionAttribute)) != null) engine.AddExtensions(t);
    }
}
```