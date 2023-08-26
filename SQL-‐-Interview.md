1. Where excluding some value in the column which has **NULL**, 
 - Make sure to use both value exclusion and null inclusion in the clause
 - Also make a note that when checking for null, use (c.referee_id is null) in place of (c.referee_id = null)
 - Ex: where c.referee_id !=2 AND c.referee_id is null

2. Group by clause is applied only after filtering clause
 - from Table where (row filtering clause) group by (clause)

3. To check the string length use -> "length"

4. when joining two tables, mention the from clause "Left Table" -> then "Join Type" ->then "Left Table" -> then "Column Match Criteria" 

5. 
