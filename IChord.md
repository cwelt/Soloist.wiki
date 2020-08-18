# [IChord](IChord) Interface

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

***

## Summary 
Represents a single musical note instance.  
Each note is represented by a note [duration](IDuration)
and an absolute [pitch](NotePitch),  
which also determines it's [name](NoteName). 

## Defintion
```C#
public interface INote
{
    NoteName? Name { get; }
    NotePitch Pitch { get; }
    IDuration Duration { get; }
}
```
***

## Properties 
Property Name | Type                   | Description   
--------------| -----------------------|---------------------------------
Name          | [NoteName](NoteName)   | The note's name (for example "A").
Pitch         | [NotePitch](NotePitch) | The note's absolute pitch.
Duration      | [IDuration](IDuration) | The note's duration.
