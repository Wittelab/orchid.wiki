Getting all the correct dependencies for any software project can be quite painful, so if you're having trouble installing orchid manually, you should give the orchid docker image a try. 

## Installing docker


```Shell
docker run -p 8888:8888 orchid
```

To be able to connect to the mysql database inside

```Shell
docker run -p 8888:8888 -p 3306:3306 orchid
```