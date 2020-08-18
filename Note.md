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
[Note(NotePitch,IDuration](Note(NotePitch,IDuration)) | Constructs a note based on the given pitch and duration.
[Note(NotePitch,byte,byte)](Note(NotePitch,byte,byte))| Constructs a notes based on the given pitch and duration's numerator and denominator.
[Note(NotePitch)](Note(NotePitch))                    | Constructs a note based on the given pitch and a default duration.

***

## Properties 
Property Name | Type                   | Description   
--------------| -----------------------|---------------------------------
Name          | [NoteName](NoteName)   | The note's name (for example "A").
Pitch         | [NotePitch](NotePitch) | The note's absolute pitch.
Duration      | [IDuration](IDuration) | The note's duration.

***

## Methods
Method Name                                            | Return Type            | Description   
-------------------------------------------------------| -----------------------|---------------------------------------------------------------
[ToString](Note.ToString)                              | string                 | Return A string representing the note's instance state.
[GetNoteNameByNotePitch](Note.GetNoteNameByNotePitch)  | [NoteName](NoteName)   | Returns the note name which corresponds to the given note pitch.
