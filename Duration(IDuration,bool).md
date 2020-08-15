# [Duration(IDuration,bool)](Duration(IDuration,bool)) Constructor

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Copy constructor: constructs an [IDuration](IDuration) instance 
based on the **duration** parameter value. 

## Source Code 
```C#
public Duration(IDuration duration, bool reduceToLowestTerms = true)
    : this(duration.Numerator, duration.Denominator, reduceToLowestTerms) { }
```

## Parameters

Name                    | Type                   | Description   
------------------------| -----------------------|-------------------------------------
**duration**            | [IDuration](IDuration) | The duration to copy the values from.
**reduceToLowestTerms** | bool                   | Determines whether to reduce the numerator and denominator do their lowest terms.