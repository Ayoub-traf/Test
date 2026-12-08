ClearCollect(colSuiviSegA; ForAll(Sort(Distinct(colPACA; SEGMENT); Value); {Seg: Value}));;
ClearCollect(colSuiviETBA; ForAll(Sort(Distinct(colPACA; ENTITE); Value); {Nom: Value}));;
ClearCollect(
    colMatA;
    Ungroup(
        ForAll(
            colSuiviSegA As s;
            ForAll(
                colSuiviETBA As e;
                {
                    Seg: s.Seg;
                    Nom: e.Nom;
                    Compl: Sum(Filter(colPACA; SEGMENT = s.Seg; ENTITE = e.Nom; Decision.Value = "Validé"; VOLUMEDEMANDE > VOLUME); VOLUMEDEMANDE - VOLUME)
                }
            )
        );
        Value
    )
);;
ClearCollect(colFiltreETBA; {Nom: "Tous les établissements"});;
Collect(colFiltreETBA; colSuiviETBA);;
ClearCollect(colFiltreSegA; {Seg: "Tous les segments"});;
Collect(colFiltreSegA; colSuiviSegA)