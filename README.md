# Test


Patch(colPACA; LookUp(colPACA; ID = ThisItem.ID); {VOLUMEDEMANDE: If(IsBlank(txtVolume_1.Text); Blank(); Value(txtVolume_1.Text))});;
Set(varLigneA; LookUp(colPACA; ID = ThisItem.ID));;
Reset(txtPopupComm_A);;
Set(varPopupA; true)



If(IsBlank(ThisItem.VOLUMEDEMANDE); ""; Text(ThisItem.VOLUMEDEMANDE))