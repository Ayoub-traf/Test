# Test

concat('_api/web/lists/getbytitle(''Modele PAC Trim'')/items?$select=Id&$top=1&$filter=', uriComponent(concat('field_2 eq ''', replace(string(items('Appliquer_à_chacun')?['SEGMENT']), '''', ''''''), ''' and field_5 eq ''', replace(string(items('Appliquer_à_chacun')?['CODE PRISCOP']), '''', ''''''), ''' and Campagne eq ''', outputs('Campagne'), '''')))