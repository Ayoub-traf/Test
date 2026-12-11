If(
    IsBlank(txtVolume_1.Text) || !IsNumeric(txtVolume_1.Text);
    Notify("Saisissez un volume demandé"; NotificationType.Error);
    Value(txtVolume_1.Text) < ThisItem.VOLUME;
    Notify("Le volume saisi (" & Value(txtVolume_1.Text) & ") est inférieur au volume proposé (" & ThisItem.VOLUME & ")"; NotificationType.Error);
    Value(txtVolume_1.Text) > ThisItem.VOLUME && IsBlank(Trim(ThisItem.Commentaire));
    Notify("Un commentaire est obligatoire quand le volume demandé dépasse le volume proposé"; NotificationType.Error);
    Patch('Model PAC Annuel'; LookUp('Model PAC Annuel'; ID = ThisItem.ID); {Decision: {Value: "Validé"}; VOLUMEDEMANDE: Value(txtVolume_1.Text); Commentaire: ThisItem.Commentaire; DecidePar: User().Email; DateDecision: Now()});;
    Patch(colPACA; ThisItem; {Decision: {Value: "Validé"}; VOLUMEDEMANDE: Value(txtVolume_1.Text); Commentaire: ThisItem.Commentaire; DecidePar: User().Email; DateDecision: Now()});;
    Notify("Volume validé"; NotificationType.Success)
)