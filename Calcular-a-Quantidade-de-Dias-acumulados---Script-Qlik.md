Considerando SK_ANO_MES um campo inteiro que armazena o ano/mes no seguinte formato: 202001 

round(monthend( Date (mid(SK_ANO_MES,1,4)&'-'&mid(SK_ANO_MES,5,2)&'-01', 'YYYY-MM-DD')) - Date (mid(SK_ANO_MES,1,4)&'-01-01', 'YYYY-MM-DD'))
