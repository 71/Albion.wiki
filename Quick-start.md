# Creating an extension
## Extension class
```csharp
[Extension(ID = "a")]
public static class Commands { }
```
## Sentence method
```csharp
// In a static class with an Extension Attribute
[Sentence("Count from {one} to {two}", "Display every number between {one} and {two}")]
public static string Count([Converter]int one, [Converter]int two) { }
```

# Using the engine
## Create it
```csharp
Engine e = new Engine("en-US");
```
## Add extensions
```csharp
e.Subscribe( typeof(Commands), ... );
e.Subscribe<MyExtension>( new MyExtension() );
```
## Asking for an Answer
```csharp
Answer answer = e.Ask("Count from ten to a hundred and twenty-nine.");
```
## Using the Answer
```csharp
string result;
if (answer.Failed) throw answer.Error;
else result = (string)answer.Call();
```
## (Optional: Add extensions from PCL)
*Warning: only a few devices can do that.*
```csharp
public static void AddExtensionsFromFiles(this Engine e, params string[] paths)
{
    foreach (string path in paths)
    {
        Assembly a = Assembly.LoadFrom(path);
        foreach (Type t in a.GetTypes())
            if (t.IsClass && t.GetCustomAttribute(typeof(ExtensionAttribute)) != null) e.Subscribe(t);
    }
}
```