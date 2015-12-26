## Snippet
````csharp
// Since Xamarin doesn't support Assembly.Load*(), the following method isn't included by default in Albion.
public static void AddExtensionsFromFiles(this Engine engine, params string[] files)
{
    foreach (string file in files)
    {
        Assembly a = Assembly.LoadFrom(file);
        foreach (Type t in a.GetTypes())
            if (t.IsClass && t.GetCustomAttribute(typeof(ExtensionAttribute)) != null) engine.Subscribe(t);
    }
}
````

## Usage
````csharp
// AlbionMaths.cs
[Extension(ID = "maths")]
public static class Special
{
    [Sentence("{n} squared")]
    public static int Squared([Converter("Number")]int n)
    {
        return n * n;
    }
}
    
// Main.cs
Engine engine = new Engine();
engine.AddExtensionFromFile("AlbionMaths.dll");
Answer answer = engine.Ask("Sixteen squared");
int squared = (int)aa.Call();

// Result: squared = 256
````