*That was expected: V2 checks for errors, and throws exceptions whereas V1 doesn't. 
Only Ask() can be improved now...*

## Benchmarks:
The following code is executed:
```csharp
Stopwatch sub = Stopwatch.StartNew();
Engine e = new Engine("en-US");
e.Subscribe(typeof(Commands));
sub.Stop();

Stopwatch success = Stopwatch.StartNew();
for (int s = 0; s < i; s++) e.Ask("Remind me to do my homework in " + s + " minutes").Call();
success.Stop();

Stopwatch suggest = Stopwatch.StartNew();
for (int s = 0; s < i; s++) e.Suggest("Hey Greg!");
suggest.Stop();

Stopwatch fail = Stopwatch.StartNew();
for (int s = 0; s < i; s++) e.Ask("HELLOYOU");
fail.Stop();

return "Initialized Albion V1 in " + sub.Elapsed.TotalMilliseconds + " milliseconds.\n"
     + "Retrieved and executed " + i + " advanced methods in " + success.Elapsed.TotalMilliseconds + " milliseconds.\n"
     + "Retrieved " + i + " failed methods in " + fail.Elapsed.TotalMilliseconds + " milliseconds.\n"
     + "Got suggestions " + i + " times in " + suggest.Elapsed.TotalMilliseconds + " milliseconds.\n";
```
using ``` System.Diagnostics.Stopwatch ```
and with the following extension:
```csharp
[Extension(Language = "en-US")]
static class Commands
{
    [Sentence("Remind me to {todo} in {min} minutes")]
    public static string RemindMe(string todo, string min)
    {
        return "Okay, I'll remind you to " + todo + " in " + min + " minutes.";
    }

    [Sentence("Remind me to {todo}")]
    public static string RemindMe(string todo)
    {
        return "Okay, I'll remind you to " + todo + ".";
    }

    [Sentence("Hey {you}")]
    public static string Hello(string you)
    {
        return "I'm " + you + ".";
    }

    [Sentence("Rappelle moi de {todo}", Language = "fr-FR")]
    [Sentence("Rappelle moi d'{todo}", Language = "fr-FR")]
    public static string RemindMeFR(string todo)
    {
        return "D'accord, je vous le rappelerai.";
    }
}
```

## Results:
**Subscribing to an extension:** 0.38 ms  
**Finding and executing a thousand methods:** 70.32 ms  
**Finding a thousand failed methods:** 24.04 ms  
**Suggesting methods a thousand times:** 73.50 ms

## System specs:
```
OS:                  Windows 8.1 Pro 64-bit
Processor:           Intel(R) Core(TM) i7-4710HQ CPU @ 2.50GHz (8 CPUs)
Memory:              8192MB RAM
```