# Test


If(
    IsBlank(txtVolume_1.Text);
    Notify("Saisissez un volume demandé"; NotificationType.Error);
    Value(txtVolume_1.Text) < ThisItem.VOLUME;
    Notify("Le volume saisi (" & Value(txtVolume_1.Text) & ") est inférieur au volume proposé (" & ThisItem.VOLUME & ")"; NotificationType.Error);
    IsBlank(ThisItem.Commentaire);
    Notify("Un commentaire est obligatoire pour valider le volume demandé"; NotificationType.Error);
    Patch('Modele PAC Annuel'; LookUp('Modele PAC Annuel'; ID = ThisItem.ID); {Decision: {Value: "Validé"}; VOLUMEDEMANDE: Value(txtVolume_1.Text); Commentaire: ThisItem.Commentaire; DecidePar: User().Email; DateDecision: Now()});;
    Patch(colPACA; ThisItem; {Decision: {Value: "Validé"}; VOLUMEDEMANDE: Value(txtVolume_1.Text); DecidePar: User().Email; DateDecision: Now()});;
    Notify("Volume validé"; NotificationType.Success)
)