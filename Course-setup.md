If we're running course on CEMS, we will get a bare bones Linux "tenancy". These are some notes on how I got Anaconda and Jupyterhub installed on it. It might be worth to review whether the CEMS people have a better way available....

(I’m missing some steps, but critically, these are )

* Enlarging the original disk using LVS. I just followed the instructions here, and it worked fine.
* Installing docker (which is quite straightforward→ see [here](https://rbgeek.wordpress.com/2013/01/27/how-to-extend-the-root-partition-in-lvm/))

Now, getting JupyerHub working is also straightforward if the right tools are used. There is a docker distribution available [here](https://github.com/jupyterhub/jupyterhub-deploy-docker) that helps a lot. One just needs to go over the instructions, but in essence, it requires

1. Set up github authentication (I’m pretty sure that local authentication can be easily provided too, but this was far easier). This just means going to github, setting up the oauth bit on their end, and then setting up some variables in the `.env` file in the main folder.
2. You then need to create some self-signed certificates to encrypt transmissions. You can do this using the openssl command, and putting the key an cert files in folder called secrets
```
    openssl req -x509 -nodes -days 365 -newkey rsa:1024 -keyout mykey.key -out mycert.pem
```
3. Create a user list with the github user names that will be available. You need at least one entry, followed by admin, and stuff it in userlist (a plain text file)
4. Build the docker image with
``` 
    make build
```
5. This image will be built using a standard scipy-notebook docker image to actually run the individual notebooks.
6. However,  in this case, we want to add some extra packages to the image, and the examples folder has an example that adds both packages and some random notebooks. The packages are added in the docker file, the notebooks are cloned from github in `docker-entrypoint.sh`.  You build the image using
```
    docker built -t my-custom-notebook
``` 
7. You then need to add the name of the image (`my-custom-notebook`) to the .env file in the main folder, under the variable
```
    DOCKER_NOTEBOOK_IMAGE=my-custom-notebook
```
8. You then launch the docker container (from the main folder):
```
    # bring down the JupyterHub container, if running 
    docker-compose down 
    
    # bring it back up 
    docker-compose up -d
```