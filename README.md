# Test


If(
    IsBlank(txtVolume.Text);
    Notify("Saisissez un volume demandé (zone vide : [" & txtVolume.Text & "])"; NotificationType.Error);
    Value(txtVolume.Text) < ThisItem.VOLUME;
    Notify("Le volume saisi (" & Value(txtVolume.Text) & ") est inférieur au volume proposé (" & ThisItem.VOLUME & ")"; NotificationType.Error);
    IsBlank(ThisItem.Commentaire);
    Notify("Un commentaire est obligatoire pour valider le volume demandé"; NotificationType.Error);
    Patch('Modele PAC Annuel'; LookUp('Modele PAC Annuel'; ID = ThisItem.ID); {Decision: {Value: "Validé"}; VOLUMEDEMANDE: Value(txtVolume.Text); Commentaire: ThisItem.Commentaire; DecidePar: User().Email; DateDecision: Now()});;
    Patch(colPACA; ThisItem; {Decision: {Value: "Validé"}; VOLUMEDEMANDE: Value(txtVolume.Text); DecidePar: User().Email; DateDecision: Now()});;
    Notify("Volume validé"; NotificationType.Success)
)