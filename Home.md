### Performance Tuning

##Best Practices

1. Avoid any transformation / function on joining condition columns. this impact the index usage by optimizer; 
2. Hints should be the last option
```markdown
* Use table alias followed by index name => `/*+ index(table_alias index_name) */` -- else optimizer ignores the index w/o any warning
* /*+parallel (table_name,4)*/ -- 4 parallel thread
* /*+ordered use_nl(alias1 alias2) */
* /*+star_transformation fact_table_name(fact_table_alias)*/
```
3. Joined columns should have same datatype; Avoid implicit conversion by database
4. Index
* Not NULL constraint on indexed column helps
* balanced tree index can be converted to BIT map index
5. Order by clause
* sort doesn't scale well with large volume of data as it spills the data to disk for sorting to avoid huge memory
6. Correlated Query
- is expensive as it runs for each row of outside table
- Pros - Good for small dataset otherwise can be expensive
7. Union or Union All
8. Few case - Converting OR into Union statement -> can give better execution time
9. Avoid the use of Having clause
- reason being - filter the data prior to satisfy the 
10. Restructure Query
- changing between operator to IN operator
11. Tuning Join order
- join fewer rows to tables later in join order
- `<smaller-table>.joining-col = <big-tab>.col2`

12. Like '%string'
create index ... customers(reverse(last_name))
13. Convert inequality to equality operator
- `Decode(col, null, 1,0)`
- Use `decode(sign(amount - z),-1,..)` to convert inequality operator into equality
14. Multi-insert using `Insert All` statement
```markdown
insert all 
when ... then into tab_1
when ... then into tab_2
select * from table_name;
```

15. Update statement - generates Undo
16. Merge statement 
17. GTT table - on commit preserve rows - handle staging ; aggregated data
18. With clause
19. Partition Pruning
- partition range iterator 
- table access full partition
20. Bind variable
```markdown 
select * from v$sql
where sql_text like '%tablename%'
;
```
- each complete sql statement is hashed and kept in library cache
- any minor variation would result in different hash and resultant location in library cache - called as hard parse
- hence recommended to use - bind variable for soft parse; 
21. NULL usage
- not null constraint - leads to better performance of index
- bit-map index behaves better handling on Null and Not null
22. Composite Index
- ordering of columns in composite index matter
- equality predicate should come first in the order
23. Bitmap join index (complex index)
- `create bitmap index <index-name> on sales(p.prod_category) from sales s, products p where s.prod_id = p.prod_id local;`
- execution time
24. Materialized View
- `alter session query_rewrite_enabled = true`
25. Star transformation
- `alter session star_transformation_enabled = true;`


## Reference
For more details see [Oracle Explain Plan](https://www.oracle.com/technetwork/database/bi-datawarehousing/twp-explain-the-explain-plan-052011-393674.pdf).

```markdown
[Link](url) and ![Image](src)
```
