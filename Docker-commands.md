## Contribuições para o desenvolvimento do GEOCEM
### Move docker data directory to another location on Ubuntu
The standard data directory used for docker is /var/lib/docker, and since this directory will store all your images, volumes, etc. it can become quite large in a relative small amount of time.
#### 1. Stop the docker daemon
```bash
sudo service docker stop
```
#### 2. Add a configuration file to tell the docker daemon what is the location of the data directory

Using your preferred text editor add a file named daemon.json under the directory /etc/docker. The file should have this content:
```bash
{ 
   "data-root": "/path/to/your/docker" 
}
```
of course you should customize the location “/path/to/your/docker” with the path you want to use for your new docker data directory.
#### 3. Copy the current data directory to the new one
```bash
sudo rsync -aP /var/lib/docker/ /path/to/your/docker
```
#### 4. Rename the old docker directory
```bash
sudo mv /var/lib/docker /var/lib/docker.old
```
This is just a sanity check to see that everything is ok and docker daemon will effectively use the new location for its data.
#### 5. Restart the docker daemon
```bash
sudo systemctl start docker
```
#### 6. Test

If everything is ok you should see no differences in using your docker containers. When you are sure that the new directory is being used correctly by docker daemon you can delete the old data directory.
```bash
sudo rm -rf /var/lib/docker.old
```
Follow the previous steps to move docker data directory and you won’t risk any more to run out of space in your root partition, and you’ll happily use your docker containers for many years to come.


### Start Docker
```bash
$ sudo systemctl start docker
```

### Modify the code and the templates and rebuild the Docker Containers
```bash
docker-compose -f docker-compose.yml build --no-cache
```
### Start Docker compose
```bash
docker-compose -f docker-compose.yml up -d
```
### Enter to the bash of the container
```bash
docker exec -it django4geonode /bin/bash
```
### Once logged in the GeoNode image, follow the logs by executing
```
tail -F -n 300 /var/log/geonode.log
```
### Stop the container
```
docker-compose stop
```
### To see the IPAdress of the container with ID_X
```bash
docker inspect ID_X | grep IPAddress.
telnet ip_x port_x
```
### Remove container
```bash
docker rm ID_container
```
### With recent versions of Docker you can see the space used with:
```bash
docker system df
# and prune it with:
docker system prune
```

The above command combines the prune command that exists for volumes, containers, networks and images:
```bash
docker volume prune

docker container prune

docker image prune

docker network prune
```
All of these have a --help option.