# [Duration](Duration) Class

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Represents a duration of a musical component such as a note or chord. 

```C#
internal class Duration : IDuration
```
### Implements [IDuration](IDuration)

## Remarks 
Each duration is assembled of two properties:   
[Numerator](IDuration.Numerator), which represents the number of beats in the duration,   
and [Denominator](IDuration.Denominator), which represents the duration of a single beat, in relation to whole note duration.   
For example, a chord which is played over half a bar, would have a duration of 1/2.  

Duration of notes and chords are calculated as the quotient of the nominator divided by the denominator,   
so for example, a duration instance of 2/4 is equivalent to 1/2. 

## Constructors
Signature                            |  Description   
-------------------------------------| ---------------------------------
[Duration(byte,byte,bool)](Duration(byte,byte,bool))   | Number of beats in the duration.
[Denominator](IDuration.Denominator)  | Length of the beat in relation to a whole note duration.
[Fraction](IDuration.Fraction)        | Quotient of the division of the duration's numerator by the duration's denominator.

## Properties 
Property Name                        | Type    | Description   
-------------------------------------| --------|---------------------------------
[Numerator](IDuration.Numerator)     | byte    | Number of beats in the duration.
[Denominator](IDuration.Denominator) | byte    | Length of the beat in relation to a whole note duration.
[Fraction](IDuration.Fraction)       | float   | Quotient of the division of the duration's numerator by the duration's denominator.


## Methods
Method Name                    | Return Type | Description   
-------------------------------| ------------|---------------------------------------------------------------------------------------------------------
[Add](IDuration.Add)           | [IDuration](IDuration)   | Adds the given duration to this duration, and returns the sum.
[Subtract](IDuration.Subtract) | [IDuration](IDuration)   | Subtracts the given duration from this duration, and returns the difference. 
[IsDenominatorPowerOfTwo ](IDuration.IsDenominatorPowerOfTwo ) | bool | Determines whether this duration's denominator is a power of two or not.


