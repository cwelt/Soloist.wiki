# [Note](Note).ToString Method

**Namespace**: [CW.Soloist.CompositionService.MusicTheory](CW.Soloist.CompositionService.MusicTheory)  
**Assembly**:  CW.Soloist.CompositionService.dll

***

## Summary
Returns a string representation of the given note instance state.

***

## Returns 
a string representation of the given note in the following form,  
where the curly brackets {} represent placeholders for the actual runtime values:  
'*{{Name={name}; Pitch={pitch}; Duration={Duration}}}*'.

***
## Source Code
```C#
public override string ToString()
{
    string name = Name?.GetDisplayName() ?? "NIL";
    string pitch = Pitch.GetDisplayName() ?? Pitch.ToString();
    return $"{{Name={name}; Pitch={pitch}; Duration={Duration}}}";
}
```