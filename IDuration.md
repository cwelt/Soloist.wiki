# IDuration Interface

**Namespace**: CW.Soloist.CompositionService.MusicTheory  
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Represents a duration of a musical component such as a note or chord. 

```C#
public interface IDuration
```

## Remarks 
Each duration is assembled of two properties: <a href="#Numerator">Take me to the opening paragraph.</a> [Numerator](#Numerator) />, 
which represents the number of beats in the duration, 
and <see cref="Denominator"/>, which represents the duration of a single beat,
in relation to whole note duration. For example, a chord which is played 
over half a bar, would have a duration of 1/2. Duration of notes and chords 
are calculated as the quotient of the nominator divided by the denominator, 
so for example, a duration instance of 2/4 is equivalent to 1/2. 

## Properties 
<p id="Numerator">Numerator</p>

