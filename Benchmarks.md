*That was expected: V2 checks for errors, and throws exceptions whereas V1 doesn't. 
Only Ask() can be improved now...*

## Benchmarks:
The following code is executed:
````csharp
int i = 1000;

// V2: Find and execute 1000 methods.
for (int s = 0; s < i; s++) v2.Ask("Hey Greg!").Call();

// V1: Find and execute 1000 methods.
for (int s = 0; s < i; s++) v1.Ex("Hey Greg!").Call();
// V1: Suggest 1000 methods
for (int s = 0; s < i; s++) v1.Suggest("Hey Greg!");

// Converting integer to string
for (int s = 0; s < i; s++) Albion.Convert.Number(s);
// Converting string to integer
for (int s = 0; s < i; s++) Albion.Convert.Number("Five hundred and twenty-one");
```
using ``` System.Diagnostics.Stopwatch ```

## Results:
### V2
**Find and execute methods:** 74.5 ms  
**Suggest methods:** *Unknown*
### V1
**Find and execute methods:** 58.1 ms  
**Suggest methods:** 176 ms
### Albion.Convert.Number()
**String to integer:** 53.2 ms  
**Integer to string:** 4.5 ms

## System specs:
```
OS:                  Windows 8.1 Pro 64-bit
Processor:           Intel(R) Core(TM) i7-4710HQ CPU @ 2.50GHz (8 CPUs)
Memory:              8192MB RAM
```