# Test

Set(varETBUniqueA; If(CountRows(Distinct(colPACA; ENTITE)) = 1; First(colPACA).ENTITE; ""));;
ClearCollect(colETBA; ForAll(Sort(Distinct(colPACA; ENTITE); Value); {Nom: Value}));;
Set(varETBSelA; If(IsBlank(varETBUniqueA) && !IsEmpty(colETBA); First(colETBA).Nom; ""));;
ClearCollect(colNiveaux; {Niv: 1}; {Niv: 2})