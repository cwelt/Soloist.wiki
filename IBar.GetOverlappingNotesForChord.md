# [IBar](IBar).GetOverlappingNotesForChord Method 

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

## Summary 
Returns a sub-list of the bar's chords which overlap the time interval of the given note,  
i.e, all the chords from this bar's 'Chords' property that are played in parallel time to the given note.

***

## Definition 
```C#
IList<IChord> GetOverlappingChordsForNote(int noteIndex);
```

## Returns 
Returns the chords that are played in parallel to given note.