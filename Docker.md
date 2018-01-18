Getting all the correct dependencies for any software project can be quite painful, so if you're having trouble installing orchid manually, you should give the orchid docker image a try. 
<br/>  
  
## Installing docker
Download and install from the [docker store](https://store.docker.com/search?type=edition&offering=community) 
You'll need to create a docker account. 
You may also wish to see if the install worked by running the hello-world program:
```Shell
docker run hello-world
```
### Boosting the memory
orchid-ml will require a bit more memory than docker's 2Gb default. To change select the docker tray icon and do:   
_Docker -> Preferences -> Advanced -> Memory to at least 8Gb -> Apply & Restart_

<br/>  
  

## Getting the orchid image
```Shell
docker pull ludidv01d/orchid:v1.0
```
<br/>  
  

## Running the orchid container:
There are several ways to run this container
#### Just to do machine learning
```Shell
docker run -p 8888:8888 ludidv01d/orchid:v1.0
```
You'll need to copy and paste the URL produced by jupyter into your web browser, and then you can start the Tissue of Origin Notebook and begin running the code. 

#### To connect to an installed database
If you'd like access to mysql as well:
```Shell
docker run -p 8888:8888 -p 3306:3306 ludidv01d/orchid:v1.0
```
#### To interactively work with orchid (to setup a customized database, for example)
Finally, if you'd like to interact with orchid on the command line:
```Shell
docker run -p 8888:8888 -p 3306:3306 -it --entrypoint /bin/bash ludidv01d/orchid:v1.0
```