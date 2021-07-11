### Performance Tuning

**Best Practices**

1. Avoid any transformation / function on joining condition columns. this impact the usage index by optimizer; 
2. Hints should be the last option
3. Use table alias followed by index name => `/*+ index(table_alias index_name*/` -- else optimizer ignores the index w/o any warning
```markdown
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

## Reference
For more details see [Oracle Explain Plan](https://www.oracle.com/technetwork/database/bi-datawarehousing/twp-explain-the-explain-plan-052011-393674.pdf).

```markdown
[Link](url) and ![Image](src)
```
