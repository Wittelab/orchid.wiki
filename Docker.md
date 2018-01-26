Getting all the correct dependencies for any software project can be quite painful, so if you're having trouble installing orchid manually, you should give the orchid docker image a try. Here's how:
<br/>  
  
## Installing docker
* Download and install Docker Community Edition from the [docker store](https://store.docker.com/search?offering=community&type=edition)
* Though it isn't required, you can create a docker account [here](https://store.docker.com/signup?next=%2F)  
* After everything is installed and clicking on the docker tray icon indicates "Docker is running", you can test the installation by running the hello-world program: `docker run hello-world` (typed in the terminal)
### Boosting the memory
*  orchid-ml will require more memory than docker's 2Gb default. To change this setting, select the docker tray icon and click:   
_Docker -> Preferences -> Advanced -> Memory to at least 4Gb -> Apply & Restart_
*  Wait for docker to restart
>Note: For the Tissue of Origin demo, you'll need at least 64Gb of RAM if you'd like to preprocess data yourself, otherwise you can skip this section in the notebook and load the pre-generated file.  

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
docker run -p8400:8400 --init lucidv01d/orchid:v1.0
```
After it starts, you'll need to copy and paste the URL produced by jupyter (`http://0.0.0.0:8400/`) into your web browser, and then you can start the *Tissue of Origin Notebook* to begin running the code. Feel free to proceed to [Machine Learning](Learning).  

  
#### I'd like to be able to create & connect to an orchid-db database and do machine learning with orchid-ml
This can be accomplished by launching a separate mysql docker instance and rebuilding orchid with the proper environment variables specified in the Dockerfile. _A docker-compose file is being developed to do this for you, so hang tight!!_
