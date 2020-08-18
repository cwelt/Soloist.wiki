# [Note](Note)(NotePitch,IDuration) Constructor

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Constructs a new note instance based on a given pitch and duration.

## Source Code 
```C#
public Note(NotePitch pitch, IDuration duration)
{
    Pitch = pitch;
    Name = GetNoteNameByNotePitch(pitch);
    Duration = new Duration(duration.Numerator, duration.Denominator);
}
```

## Parameters
Name                    | Type                   | Description   
------------------------| -----------------------|-------------------------------------
**pitch**               | [NotePitch](NotePitch) | MIDI absolute pitch value.
**duration**            | [IDuration](IDuration) | Duration of new note.