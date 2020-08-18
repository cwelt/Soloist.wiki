# [Duration](Duration) Class

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

***

## Summary 
Represents a single musical note instance.  
Each note is represented by a note [duration](IDuration)
and an absolute [pitch](NotePitch),  
which also determines it's [name](NoteName). 

#### Implements [INote](INote).

***

## Definition 
```C#
internal class Note: INote
{
    //internal static constants 
    private const int NumberOfUniqueChromaticNotes = 12;
    private const int MidiMinimumPitchValue = 0;
    private const int MidiMaximumPitchValue = 127;

    // INote interface properties 
    public IDuration Duration { get; }
    public NoteName? Name { get; }
    public NotePitch Pitch { get; }

    // Constructors
    public Note(NotePitch pitch, IDuration duration) { ... } 
    public Note(NotePitch pitch, byte nominator, byte denominator) { ... }
    public Note(NotePitch pitch) { ... }
    
    // Methods
    private static NoteName? GetNoteNameByNotePitch(NotePitch notePitch) { ... }
    public override string ToString() { ... }
}
```


***

## Constructors
Signature                                             |  Description   
------------------------------------------------------| ---------------------------------
[Duration(byte,byte,bool)](Duration(byte,byte,bool))  | Constructs a duration based on a numerator and a denominator.
[Duration(IDuration,bool)](Duration(IDuration,bool))  | Constructs a duration based on an existing duration. 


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
[Add](Duration.Add)           | [IDuration](IDuration)   | Adds the given duration to this duration, and returns the sum.
[Subtract](Duration.Subtract) | [IDuration](IDuration)   | Subtracts the given duration from this duration, and returns the difference. 
[IsDenominatorPowerOfTwo](Duration.IsDenominatorPowerOfTwo ) | bool | Determines whether this duration's denominator is a power of two or not.
[ToString](Duration.ToString) | string | Returns a string that represents the current duration. 
[GreatestCommonDivisor](Duration.GreatestCommonDivisor) | int | Returns GCD of two given natural numbers.


***
## Operators 
This class overrides the following comparison operators: '<=', '>=', '<' and '>',  
so these can be used to compare the length of a given duration instance to another.


