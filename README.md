
Notify("Export en cours…"; NotificationType.Information);;
Set(
    varLienSuiviA;
    ExportSuiviCSV.Run(
        "Suivi_Annuel";
        JSON(
            ForAll(
                Filter(colMatA; Compl > 0);
                {Etablissement: Nom; Segment: Seg; Complement_demande: Compl}
            );
            JSONFormat.Compact
        )
    ).lien
);;
Launch(varLienSuiviA & "?download=1")