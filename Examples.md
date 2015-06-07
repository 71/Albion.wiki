## Count from a value to another

````csharp
[Sentence("Count from {start} to {end}")]
public static Count([Converter]int start, [Converter]int end)
{
    if (start < end)
        for (int i = start; i < end + 1; i++) Console.WriteLine( Converters.Number(i) );
    else if (start > end)
        for (int i = start; i > end - 1; i--) Console.WriteLine( Converters.Number(i) );
    else if (start == end)
        Console.WriteLine( Converters.Number(start) );
}
````

## Say "hello" in multiple languages
````csharp
[Sentence("Hello {you}", Language = "en-US")]
[Sentence("Bonjour {you}", Language = "fr")]
[Sentence("Guten tag {you}", Language = "de")]
public static string Greet(Sentence s, string you)
{
    if (s.Attr.Language == "en-US") return "Hey!";
    else if (s.Attr.Language == "fr") return "Salut !";
    else if (s.Attr.Language == "de") return "Hallo!";
    else return "Holà!";
}
````