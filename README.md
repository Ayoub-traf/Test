# Test

Set(varETBUnique; If(CountRows(Distinct(colPAC; ENTITE)) = 1; First(colPAC).ENTITE; ""));;
ClearCollect(colETB; ForAll(Sort(Distinct(colPAC; ENTITE); Value); {Nom: Value}));;
Set(varETBSel; If(IsBlank(varETBUnique) && !IsEmpty(colETB); First(colETB).Nom; ""));;
ClearCollect(colSegments; {Seg: "Tous les segments"});;
Collect(colSegments; ForAll(Sort(Distinct(Filter(colPAC; IsBlank(varETBSel) || ENTITE = varETBSel); SEGMENT); Value); {Seg: Value}))