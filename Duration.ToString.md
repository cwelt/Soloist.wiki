# [Duration](Duration).ToString Method

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

***

## Summary
Returns a string representation of the given duration in the form of 'numerator / denominator'.

***

## Returns 
A string representation of the given duration in the form of 'numerator / denominator.

***
## Source Code
```C#
public override string ToString() => $"{Numerator}/{Denominator}";
```