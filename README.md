# Test

Set(varETBExport; If(IsBlank(varETBSel); varETBUnique; varETBSel));;
Notify("Export en cours…"; NotificationType.Information);;
Set(varLien; ExportCSVPAC.Run(varETBExport; varCampagne).lien);;
Launch(varLien & "?download=1")