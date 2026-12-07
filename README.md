# Test


concat('_api/web/lists/getbytitle(''Model PAC Annuel'')/items?$select=Id&$top=1&$filter=', uriComponent(concat('ENTITE eq ''', replace(string(items('Apply_to_each')?['ENTITE']), '''', ''''''), ''' and SEGMENT eq ''', replace(string(items('Apply_to_each')?['SEGMENT']), '''', ''''''), ''' and CONTROLE eq ''', replace(string(items('Apply_to_each')?['CONTROLE']), '''', ''''''), ''' and Campagne eq ''', replace(string(items('Apply_to_each')?['CAMPAGNE']), '''', ''''''), '''')))