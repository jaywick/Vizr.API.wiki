## Providing results
Let's create our first Vizr provider!

Implement the [IResultsProvider](https://github.com/jaywick/Vizr.API/blob/master/IResultProvider.cs)

```csharp
public class SampleProvider : Vizr.API.IResultProvider { ... }
```

Implement the [IResult](https://github.com/jaywick/Vizr.API/blob/master/IResult.cs)

```csharp
public class SampleResult : Vizr.API.IResult { ... }
```

## Adding Preferences

Implement [IProviderPreferences](https://github.com/jaywick/Vizr.API/blob/master/IProviderPreferences.cs)

```csharp
public class SamplePrefs : Vizr.API.IProviderPreferences
{
    SamplePrefs
    {
         // set defaults for properties
    }

    // properties
}
```

Update your Provider

```csharp
public class SampleProvider : API.IResultProvider, API.IHasPreferences<SamplePrefs>
{
    public SamplePrefs Preferences { get; set; }

    // ...
}
```