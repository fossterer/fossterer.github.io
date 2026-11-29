# Web Development Series - Part 8 - Turning Dockerfile into Docker Compose

* Yesterday, I was able to extract nginx.conf file into the same location as my *Docekrfile* and 2 other website dist/ folders using [Nginx - Docker Hub Documentation](https://hub.docker.com/_/nginx)

*Note:* I only added/edited the 2 `server` blocks inside `http`
```nginx
$ more conf/nginx.conf 

user  nginx;
worker_processes  auto;

error_log  /var/log/nginx/error.log notice;
pid        /run/nginx.pid;


events {
    worker_connections  1024;
}


http {
    include       /etc/nginx/mime.types;
    default_type  application/octet-stream;

    log_format  main  '$remote_addr - $remote_user [$time_local] "$request" '
                      '$status $body_bytes_sent "$http_referer" '
                      '"$http_user_agent" "$http_x_forwarded_for"';

    access_log  /var/log/nginx/access.log  main;

    sendfile        on;
    #tcp_nopush     on;

    keepalive_timeout  65;

    #gzip  on;

    include /etc/nginx/conf.d/*.conf;

    server {
      server_name firstwebsite.com;

     	location / {
     	    root sites/first-website-com;
     	}
    }

    server {
    	server_name secondwebsite.fossterer.com;
    
    	location / {
    	    root sites/second-website-com;
    	}
    }
}
```
* There are commands to be typed in the interactive terminal which I want to turn into an automatable fashion now. See [this](https://hub.docker.com/_/nginx#mount-your-configuration-file) and [this](https://hub.docker.com/_/nginx#build-a-new-image-with-your-configuration-file) for that manual approach
* The outline is: Start a docker-compose.yaml --> Pull nginx official image --> bring out its in-built nginx.conf to my host as a mountable item --> edit it so it can serve my 2 sites

## Process
* Inside raspberry pi filesystem, where I put all my docker compose stacks, I setup another folder named *nginx* and created a *docker-compose.yml* file following [this link](https://hub.docker.com/_/nginx#running-nginx-in-debug-mode). This serves new nginx container from port 8081
```conf
$ more docker-compose.yml 
name: nginx-compose

services:
  web:
    image: nginx
    volumes:
      - ./conf/nginx.conf:/etc/nginx/nginx.conf:ro
      - ../../www:/etc/nginx/sites
    ports:
      - "8081:80"

```
* I brought the previously setup container from *Dockerfile* down. It used to be served from port 8080
* Then I changed in Cloudflare Tunnel configuration, the port number
* First attempt to access the website - failed with HTTP 404. *Reason:* In my *nginx.conf*, I wrote the site should be found on disk at *sites/domain-name-com*. This log can be seen when I ran the usual **docker compose logs -f**! That tells our *docker-compose.yml* is good
* I mapped the *../../www* location on host machine to */etc/nginx/sites* the nginx container is looking for. I brought the compose stack down and then up again. On this second attempt, the website responded! So I don't need a *Dockerfile* and image for these *static sites*

## Automating build pipelines for (static) blogs, marketing sites etc. as well as (dynamic) web services
* Now we know that my static files just live on their own inside *www* folder
* The nginx process that serves them out to browsers worldwide can stay undisturbed while I update these files themselves
* Here's the workflow:
  * Code for 2 websites stays on my laptop. I edit and build those using `npm run dev`
  * When ready to productionize i.e to send static files out to *dist/* folder, I use `npm run build`
  * After that, I have to run an `scp ...` command to send those *dist/* contents into my RaspberryPi.
    * Now, I can just update my `package.json`, in each of the repos on my local machine to also do ` .. && scp ..` everytime I do `npm run build`
    * I'd do the same for any of the future static sites I develop! So `npm run dev` while devleopment in progress and just `npm run build` pushes built content out to destination server to make it live!
* For dynamic web services, I'd have to come up with a process in the future
  * Unlike static files, I'd then have to reboot the Python/Node/Java process in addition to providing them new deployments 
  * Those services themselves might be Docker images I push to a private Docker repository which will be refreshed when I perform `docker compose down && docker compose pull && docker compose up -d` on my Raspberry Pi on a per day basis
