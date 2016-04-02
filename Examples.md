## Say "hello" in multiple languages
````csharp
[Sentence("Hello {you}", Language = "en")]
[Sentence("Bonjour {you}", Language = "fr")]
[Sentence("Guten tag {you}", Language = "de")]
public static string Greet(SentenceAttribute s, string you)
{
    if (s.Language == "en") return "Hey!";
    else if (s.Language == "fr") return "Salut !";
    else if (s.Language == "de") return "Hallo!";
    else return "Holà!";
}
````

## Use a non-static class to get informations
````csharp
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
e.Subscribe( stats.GetType() );
e.Subscribe( typeof(Translator) ); // note: it doesn't exist.

string input = "Translate 'Adieu' to English";
stats.LastCommand = input;
e.Ask(input);

string l = e.Ask("What's my last question").Call(stats);
// => "Translate 'Adieu' to English"
````