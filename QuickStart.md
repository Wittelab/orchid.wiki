If you do not wish to build a local database and prefer to connect to the twelve tissue multi cancer database generated for our publication, simply download orchid as described in the install guide up through the section **Getting Orchid**,  install the required python modules in **Anaconda/Python modules**, and use this connection uri when performing machine learning:

```python
db_uri = "mysql://orchid:orchid@wittelab.ucsf.edu:9900/multi25_20170710"
MutationMatrix(db_uri=db_uri)
```


1. [Installing orchid](Installing)
2. [Performing Machine Learning](Learning)