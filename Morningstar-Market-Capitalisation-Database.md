This query provides the total number of shares outstanding for all instruments listed on the ASX for each year:

```sql
select SUM(SharesOutstanding), year(AsOfDate) Year
from ms_anz_prc_mktcap
group by Year
order by Year asc
```