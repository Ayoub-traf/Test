;;
ClearCollect(colETBDem; Filter(colSuiviETBA As e; CountRows(Filter(colMatA; Nom = e.Nom; Compl > 0)) > 0));;
ClearCollect(colSegDem; Filter(colSuiviSegA As s; CountRows(Filter(colMatA; Seg = s.Seg; Compl > 0)) > 0));;
ClearCollect(colETBAff; colETBDem);;
Reset(cbETBAjout);;
ClearCollect(colFiltreSegA; {Seg: "Tous les segments"});;
Collect(colFiltreSegA; colSegDem)