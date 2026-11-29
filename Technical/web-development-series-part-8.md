# Web Development Series - Part 8 - Turning Dockerfile into Docker Compose

* Yesterday, I was able to extract nginx.conf file into the same location as my *Docekrfile* and 2 other website dist/ folders using [Nginx - Docker Hub Documentation](https://hub.docker.com/_/nginx)
* There are commands to be typed in the interactive terminal which I want to turn into an automatable fashion now
* The outline is: Start a docker-compose.yaml --> Pull nginx official image --> bring out its in-built nginx.conf to my host as a mountable item --> edit it so it can serve my 2 sites

## Automating build pipelines for (static) blogs, marketing sites etc. as well as (dynamic) web apps
