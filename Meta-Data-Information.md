Meta data information is stored in two separate csv files (for redundancy_ and tables on BigQuery. The basic tables are as follows 

**Calculating Closest Gage Initially**
The closest gage is calculated by computing by leveraging a cross join between the meta_gage and the meta_sites table. Then we can compute the haversine distance between the lat_gage/lon_gage and the lat_site/lon_site. This will give us the total distance for between every gage and weather station in the dataset. Next we can run a secondary query  
```
 WITH cte AS
  ( SELECT gage_id, row_id, distance
           ROW_NUMBER() OVER (PARTITION BY gage_id
                              ORDER BY value DESC
                             )
             AS rn
    FROM t
  )
SELECT gage_id, site_id, distance, rn
FROM cte
WHERE rn <= 3
ORDER BY distance, rn;
```
*** Calculating Updates **

