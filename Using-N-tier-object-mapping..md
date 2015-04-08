# How nested object mapping works

Nested object mappings using the ExecuteNObjects method; provide a way to map hierarchal JOINs into a class reference set. This is especially beneficial when dealing with JSON and structural data sets.

## Scenario 2 - Left joins by two tables

`|---------|     |---------|
| Table A | --> |         |
|---------|     | Table B |
				|         |
				|---------|
`

As an example the reader may return the following query. For each Table A, there can be multiple Table B's by the join.

Table A							Table B
-----------------------------------------------------------
Id		Name		Created		Id		Summary
-----------------------------------------------------------
1*		'Sample A'	01/01/14	3*		'Sample A, summary 1'
1		'Sample A'	01/01/14	4*		'Sample A, summary 2'
1		'Sample A'	01/01/14	5*		'Sample A, summary 4'
2*		'Sample B'	11/11/14	7*		'Sample B, summary 1'
2		'Sample B'	11/11/14	8*		'Sample B, summary 2'

For each * the DataSourceFormatter will create a new instance object. The formatter will then search for a collection property 
of the previous class to march.

### Class set

	ClassA {
		Id,
		Name,
		Created,
		ClassBs []
			ClassB {
				Id,
				Summary
			}
	}
