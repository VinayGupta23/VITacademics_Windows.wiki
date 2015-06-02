Hello to all potential contributors. This page is a set of guidelines for contributions, to help promote readability and coordination.

It is requested that the following be kept in mind when contributing to the repository:

### Nomenclature

1. Name types, functions and properties in PascalCase.
2. Name local variables and parameters in camelCase.
3. Name fields and private members in _camelCase.
4. Name constants in UPPER_CASE.

See the following code block for example:
```C#
class SampleClass
{
    // Constants and fields
    public const WEBSITE_BASE_URL = "https://github.com/VinayGupta23/";
    private int _count;
        
    // Properties
    public string CustomPath { get; private set; }
    
    // Methods
    public void AddToBasePath(string relativePath)
    {
        CustomPath = WEBSITE_BASE_URL + relativePath;
    }
}
```

### Conventions

1. For any method that uses asynchronous calls (i.e. `async` and `await`, etc.), terminate the method name with 'Async'. For example: (`DoSomethingAsync()` and not `DoSomething()`)

```C#
public async void DoSomethingAsync()
{
    await Task.Run(() =>
       {
           for (int i = 0; i < 100000; i++) i = 2 * i + 1;
       });
}
```