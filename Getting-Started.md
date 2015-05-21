## Providing results
Let's create our first Vizr provider!

Implement the provider

```csharp
public class SampleProvider : Vizr.API.IResultProvider { ... }
```

Implement the result

```csharp
public class SampleResult : Vizr.API.IResult { ... }
```

## Adding Preferences

Implement Preferences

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

Update the Provider

```csharp
public class SampleProvider : API.IResultProvider, API.IHasPreferences<SamplePrefs>
{
    public SamplePrefs Preferences { get; set; }

    // ...
}
```