# [IDuration](IDuration).Subtract Method

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

***

## Summary
Subtracts the given duration from this duration instance,     
and returns the difference length between them as a new duration. 

***

## Remarks 
The argument's length must be equal or shorter than this duration's length.

***

## Parameters

Name         | Type                   | Description   
-------------| -----------------------|---------------------------------------------
**duration** | [IDuration](IDuration) | The duration to subtract from this duration.

***

## Returns 
The new duration which is the result of the subtraction.

***
## Source Code
```C#
public IDuration Subtract(IDuration duration)
{
    return MusicTheoryServices.DurationAritmetic(MusicTheoryServices.AritmeticOperation.Subtract, this, duration)
        .ReduceFractionToLowestTerms();
}
```