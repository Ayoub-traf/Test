# Test


concat('_api/web/lists/getbytitle(''Model PAC Annuel'')/items?$select=Id&$top=1&$filter=', uriComponent(concat('field_4 eq ''', replace(string(items('Apply_to_each')?['ENTITE']), '''', ''''''), ''' and field_2 eq ''', replace(string(items('Apply_to_each')?['SEGMENT']), '''', ''''''), ''' and field_1 eq ''', replace(string(items('Apply_to_each')?['CONTROLE']), '''', ''''''), ''' and Campagne eq ''', replace(string(items('Apply_to_each')?['CAMPAGNE']), '''', ''''''), '''')))