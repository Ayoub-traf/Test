# Test



;;
ClearCollect(colFiltreETB; {Nom: "Tous les établissements"});;
Collect(colFiltreETB; colSuiviETB);;
ClearCollect(colFiltreSeg; {Seg: "Tous les segments"});;
Collect(colFiltreSeg; colSuiviSeg)