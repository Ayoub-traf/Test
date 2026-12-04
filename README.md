# Test


concat('_api/web/lists/getbytitle(''Model PAC Annuel'')/items?$select=Id&$top=1&$filter=', uriComponent(concat('ENTITE eq ''', replace(string(items('Appliquer_à_chacun')?['ENTITE']), '''', ''''''), ''' and SEGMENT eq ''', replace(string(items('Appliquer_à_chacun')?['SEGMENT']), '''', ''''''), ''' and CONTROLE eq ''', replace(string(items('Appliquer_à_chacun')?['CONTROLE']), '''', ''''''), ''' and Campagne eq ''', outputs('Campagne'), '''')))