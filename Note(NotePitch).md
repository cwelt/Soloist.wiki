# [Note](Note)(NotePitch,byte,byte) Constructor

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Copy Constructor: constructs a new note based on an existing note.  
This is done with a deep copy.

## Source Code 
```C#
public Note(INote note)
    : this(note.Pitch, note.Duration) { }
```

## Parameters
Name                    | Type                   | Description   
------------------------| -----------------------|--------------
**note**                | [INote](INote)         | Note to copy.