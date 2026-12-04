# Test


if(empty(items('Appliquer_à_chacun')?['DTAPPLI']), null, if(contains(string(items('Appliquer_à_chacun')?['DTAPPLI']), '/'), concat(substring(string(items('Appliquer_à_chacun')?['DTAPPLI']), 6, 4), '-', substring(string(items('Appliquer_à_chacun')?['DTAPPLI']), 3, 2), '-', substring(string(items('Appliquer_à_chacun')?['DTAPPLI']), 0, 2)), if(contains(string(items('Appliquer_à_chacun')?['DTAPPLI']), '-'), items('Appliquer_à_chacun')?['DTAPPLI'], addDays('1899-12-30', int(items('Appliquer_à_chacun')?['DTAPPLI']), 'yyyy-MM-dd'))))