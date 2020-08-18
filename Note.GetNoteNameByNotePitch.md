# [Note](Note).GetNoteNameByNotePitch Method 

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Returns the note name which corresponds to the given note pitch. 

## Definition
```C#
private static NoteName? GetNoteNameByNotePitch(NotePitch notePitch) { ... }
```

## Parameters

Name          | Type                   | Description   
--------------| -----------------------|---------------------------------
**notePitch** | [NotePitch](NotePitch) | MIDI absolute pitch value.

## Returns 
The name of the note represented by the given pitch.