# Test


ClearCollect(colSuiviSeg; ForAll(Sort(Distinct(colPAC; SEGMENT); Value); {Seg: Value}));;
ClearCollect(colSuiviETB; ForAll(Sort(Distinct(colPAC; ENTITE); Value); {Nom: Value}));;
ClearCollect(
    colMat;
    Ungroup(
        ForAll(
            colSuiviSeg As s;
            ForAll(
                colSuiviETB As e;
                {
                    Seg: s.Seg;
                    Nom: e.Nom;
                    Total: CountRows(Filter(colPAC; SEGMENT = s.Seg; ENTITE = e.Nom));
                    Valides: CountRows(Filter(colPAC; SEGMENT = s.Seg; ENTITE = e.Nom; Decision.Value = "Validé"))
                }
            )
        );
        "Value"
    )
)