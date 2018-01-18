Getting all the correct dependencies for any software project can be quite painful, so if you're having trouble installing orchid manually, you should give the orchid docker image a try. Here's how:
<br/>  
  
## Installing docker
* Download and install Docker Community Edition from the [docker store](https://store.docker.com/search?offering=community&type=edition)
* If you need to create a docker account, you can do so [here](https://store.docker.com/signup?next=%2F)  
* After everything is installed and the docker tray says "Docker is running" you can test the installation by running the hello-world program: `docker run hello-world` (typed in the terminal)
### Boosting the memory
*  orchid-ml will require a bit more memory than docker's 2Gb default. To change this setting, select the docker tray icon and click:   
_Docker -> Preferences -> Advanced -> Memory to at least 4Gb (16Gb recommended) -> Apply & Restart_
*  Wait for docker to restart
<br/>  
  

## Getting the orchid image
In a terminal, type:
```Shell
docker pull lucidv01d/orchid:v1.0
```
After it finishes downloading, type `docker images`, and you should see the *lucidv01d/orchid* repository. 
<br/>  
<br/>    
  
## Running the orchid container:
There are several ways to run this container depending on what you'd like to do:
#### I just want to do machine learning with orchid-ml
```Shell
docker run -p8888:8888 --privileged lucidv01d/orchid:v1.0
```
After it starts, you'll need to copy and paste the URL produced by jupyter into your web browser, and then you can start the *Tissue of Origin Notebook* to begin running the code. Feel free to proceed to [Machine Learning](Learning).  

  
#### I'd like to be able to create & connect to an orchid-db database and do machine learning with orchid-ml
To include database access, also forward the mysql ports within the container to the host and enter interactive mode after the container starts:
```Shell
docker run -p 8888:8888 -p 3306:3306 --privileged -it --entrypoint /bin/bash lucidv01d/orchid:v1.0
```
> Note: If you have mysql installed on your machine, you may have to change the host port 3306 (first number) to something else.  

You can now proceed with creating your own database, by [obtaining data](Obtaining) to model and [building](Building) an orchid-db database. Please be aware that docker containers are ephemeral, that is they do not save data after the container is shut down. See repository 'Issues' and comment on #6 if you'd like to see persistent docker databases as a new feature.
