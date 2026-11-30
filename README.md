# Test

let
    Source = SharePoint.Files(SiteSharePoint, [ApiVersion = 15]),

    SousDossier = "Clotures et Ouvertures",
    CheminCible = "/" & CheminDossierRecosActives & "/" & SousDossier & "/",

    Filtre = Table.SelectRows(Source, each
        Text.Contains([Folder Path], CheminCible, Comparer.OrdinalIgnoreCase)
        and List.Contains({".xlsx", ".xlsm"}, Text.Lower([Extension]))
        and not Text.StartsWith([Name], "~$")
    ),

    LireRecos = Table.AddColumn(Filtre, "Data", each
        let
            nom = [Name],
            feuille = Excel.Workbook([Content], true, true){[Item = "Recos", Kind = "Sheet"]}[Data]
        in
            Table.AddColumn(feuille, "Fichier", each nom, type text)
    ),

    Combine = Table.Combine(LireRecos[Data])
in
    Combine