This query provides the daily data for instrument 'BHP' between 2015-06-01 and 2016-06-30: 

```sql
select  
    AEODNum,
    ASXCode, 
    Date, 
    Last,
    Volume,
    Value,
    DilutionFactor,
    DilutionFactorCode,
    NumberOfDilution,
    DivDilutionCode,
    DivDilution,
    CORAXDilutionCode,
    CORAXDilution,
    Listedshares 
from si_au_prc_eod 
where ASXCode = 'BHP' and Date between '2015-06-01' and '2016-06-30'
order by Date asc
```

This query downloads the ASX EOD data for all instruments listed on the ASX between 2015-06-01 and 2016-06-30.

```python
%python
from databricks_downloader import DatabricksDownloader
obj = DatabricksDownloader (globals())
r = obj.fetchDataBySQL ('''select AEODNum,ASXCode,Date,Last,Volume,Value,DilutionFactor,DilutionFactorCode,NumberOfDilution,DivDilutionCode,DivDilution,CORAXDilutionCode,CORAXDilution,Listedshares from si_au_prc_eod where Date between '2015-06-01' and '2016-06-30' order by AEODNum, Date''')
```

This query provides the total daily market volume for all instruments listed on the ASX between 2015-06-01 and 2016-06-30.

```sql
select SUM(Volume), Date
from si_au_prc_eod 
where Date between '2015-06-01' and '2016-06-30'
group by Date
```

This query provides the total number of listed shares outstanding for all instruments listed on the ASX on each day between 2015-06-01 and 2016-06-30.

```sql
select SUM(Listedshares), Date
from si_au_prc_eod 
where Date between '2015-06-01' and '2016-06-30'
group by Date
```

