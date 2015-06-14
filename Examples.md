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

## Display suggestions in a Console Application
#### *The full command will be in grey, the matched text in white and the description in cyan.*
````csharp
string input = Console.ReadLine();
Console.WriteLine();
foreach (Suggestion s in e.Suggest(input))
{
    Console.ForegroundColor = ConsoleColor.Gray;
    Console.Write(s.Result[0]);
    Console.ForegroundColor = ConsoleColor.White;
    Console.Write(s.Result[1]);
    Console.ForegroundColor = ConsoleColor.Gray;
    Console.Write(s.Result[2] + "\n");
    Console.ForegroundColor = ConsoleColor.Cyan;
    Console.WriteLine( (s.Description == "" ? "No description available" : s.Description) + "\n" );
}
````
## Use a non-static class to get informations
````csharp
[Extension]
public class Stats
{
    public string LastCommand = "";

    [Sentence("What's my last question")]
    public string Last() 
    { 
        return LastCommand;
    }
}
...
Stats stats = new Stats();

Engine e = new Engine();
e.Subscribe<Stats>(stats);
e.Subscribe( typeof(Translator) ); // note: it doesn't exist.

string input = "Translate 'Adieu' to English";
stats.LastCommand = input;
e.Ask(input);

string l = e.Ask("What's my last question").Call();
// l == "Translate 'Adieu' to English"
````
## Use optional parameters
````csharp
[Sentence("Hey {you}", "Hey")]
public static string Greet(string you = "world") 
{ 
    return "Hello " + you;
}
...
e.Ask("Hey Greg").Call(); // returns "Hello Greg"
e.Ask("Hey").Call(); // returns "Hello world"
````