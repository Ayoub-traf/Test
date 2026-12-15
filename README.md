Notify("Export en cours…"; NotificationType.Information);;
Set(
    varLienSuiviT;
    ExportSuiviCSV.Run(
        "Suivi_Trimestriel";
        JSON(
            ForAll(
                Filter(colMat; Total > 0);
                {
                    Etablissement: Nom;
                    Segment: Seg;
                    Echantillons_prevus: Total;
                    Echantillons_valides: Valides;
                    Taux_validation_pct: Round(Valides / Total * 100; 0)
                }
            );
            JSONFormat.Compact
        )
    ).lien
);;
Launch(varLienSuiviT & "?download=1")