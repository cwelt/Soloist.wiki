# [Duration(byte,byte,bool)](Duration(byte,byte,bool)) Constructor

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Copy constructor: constructs an [IDuration](IDuration) instance   
based on the given **numerator** and **denominator** parameter values. 

## Source Code 
```C#
public Duration(byte numerator = 1, byte denominator = 4, bool reduceToLowestTerms = true)
{
    if (reduceToLowestTerms)
    {
        byte gcd = (byte)GreatestCommonDivisor(numerator, denominator);
        Numerator = (byte)(numerator / gcd);
        Denominator = (byte)(denominator / gcd);
    }
    else
    {
        Numerator = numerator;
        Denominator = denominator;
    }
}
```

## Parameters
Name                    | Type | Description   
------------------------| -----|--------------------------------
**numerator**           | byte | the numerator of the duration.
**denominator**         | byte | the denominator of the duration.
**reduceToLowestTerms** | bool | Determines whether to reduce the numerator and denominator do their lowest terms.