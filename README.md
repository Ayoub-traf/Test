# Test



Filter(colSuiviETB; ddSuiviETB.Selected.Nom = "Tous les établissements" || Nom = ddSuiviETB.Selected.Nom)

Min(80; (Parent.Width - 250) / Max(1; CountRows(Filter(colSuiviETB; ddSuiviETB.Selected.Nom = "Tous les établissements" || Nom = ddSuiviETB.Selected.Nom))))