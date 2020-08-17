# [NotePitch](NotePitch) Enumeration

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)    
**Assembly**:  CW.Soloist.CompositionService.dll

***

## Summary 
Represents a note pitch.   
The pitch enumeration values in the range of [0-127] 
are identical to the pitch values in the <a href="https://www.pvsm.ru/images/kak-ya-MIDI-klaviaturu-pisal.png">MIDI note-pitch mapping</a>:

MIDI Value | Note Name | Octave | Enum Name  
-----------| ----------|--------|------------
0          | C         | -1     | CMinus1
1          | C#        | -1     | CSharpMinus1|
2          | D         | -1     | DMinus1
3          | D#        | -1     | DSharpMinus1
...        | ...       | ...    | ... 
60         | C         | 6      | C6
61         | C#        | 6      | CSharp6
62         | D         | 6      | D6
...        | ...       | ...    | ...
124        | E         | 9      | E9
125        | F         | 9      | F9
126        | F#        | 9      | FSharp9 
127        | G         | 9      | G9 



## Defintion
```C#
public interface IDuration
```

***

## Remarks 
Each duration is assembled of two properties:   
[Numerator](IDuration.Numerator), which represents the number of beats in the duration,   
and [Denominator](IDuration.Denominator), which represents the duration of a single beat, in relation to whole note duration.   
For example, a chord which is played over half a bar, would have a duration of 1/2.  

Duration of notes and chords are calculated as the quotient of the nominator divided by the denominator,   
so for example, a duration instance of 2/4 is equivalent to 1/2. 

***

## Properties 
Property Name                        | Type    | Description   
-------------------------------------| --------|---------------------------------
[Numerator](IDuration.Numerator)     | byte    | Number of beats in the duration.
[Denominator](IDuration.Denominator) | byte    | Length of the beat in relation to a whole note duration.
[Fraction](IDuration.Fraction)       | float   | Quotient of the division of the duration's numerator by the duration's denominator.

***

## Methods
Method Name                    | Return Type | Description   
-------------------------------| ------------|---------------------------------------------------------------------------------------------------------
[Add](IDuration.Add)           | [IDuration](IDuration)   | Adds the given duration to this duration, and returns the sum.
[Subtract](IDuration.Subtract) | [IDuration](IDuration)   | Subtracts the given duration from this duration, and returns the difference. 
[IsDenominatorPowerOfTwo ](IDuration.IsDenominatorPowerOfTwo ) | bool | Determines whether this duration's denominator is a power of two or not.

