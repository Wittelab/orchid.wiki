If you do not wish to build a local database but prefer to do machine learning on the twelve tissue multi cancer database generated for our publication, follow these instructions:

1. [Installing orchid with docker](Docker)
2. [Performing Machine Learning](Learning)

The uri connection string for our multi cancer database is: 
```python
db_uri = "mysql://orchid:orchid@wittelab.ucsf.edu:9900/multi25_20170710"
MutationMatrix(db_uri=db_uri)
```


