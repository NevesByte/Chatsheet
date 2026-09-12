Docker Image Management
>> docker container run image:[version]
>> docker container run image:latest
>> docker container run image: trusty
>> docker image ls
>> docker image list
>> docker image pull httpd
>> docker search --filter stars=10 httpd
>> docker search --filter is-official=true httpd
>> docker search --limit 2 httpd

Image Addressing Convention
>> docker image pull {registry}/{User Account}/{image}
>> docker tag ubuntu {User Account}/{image}
>> docker image push {registry}/{User Account}/{image}

Authenticating to Registries
>> docker login docker.io
>> docker login gcr.io
>> docker image push httpd

Image Tag
>> docker image tag httpd:alpine httpd:victor

Objects Size
>> docker system df

Removing an image locally
>> docker image list
>> docker image rm httpd:victordocker

Removing all unused images
>> docker image prune -a

Display Image Layers
>> docker image history ubuntu

Image inspect
>> docker image inspect httpd
>> docker image inspect httpd -f '{{.0s}}'
>> docker image inspect httpd -f '{{.Architecture}}'
>> docker image inspect httpd -f '{{.ContainerConfig.ExposedPorts}}'

Save and Load Images
>> docker image save alpine:latest -o alpine.tar
>> docker image load -i alpine.tar
>> docker image ls

Import and Export Operations
>> docker export <container-name> > testcontainer.tar
>> docker export -o testcontainer.tar <container name>
>> docker image import testecotainer.tar

Building a custom image
1. OS Ubuntu
2. Update apt repo
3. Install dependencies using apt
4. Install Python dependencies using pip
5. Copy source code to /apt folder
6. Run the web server using flask command

FROM Ubuntu

RUN apt-get update \&\& apt-get -y install python

RUN pip install flask flask mysql

COPY . /aptt/source-code

ENTRYPOINT FLASK\_APP=/apt/source-code/app.py flask run

>> docker build . -f Dockerfile -t victor/my-custom-app
>> docker push victor/my-custom-app

Docker Container Commit
>> docker run -d --name httpd httpd
>> docker exec -it httpd bash
>> docker container commit ' httpd customhttpd

Build Context

COPY . /aptt/source-code

>> docker build . -t my-custom-app

>> docker build /opt/my-custom-app

=> /var/lib/docker/tmp/docker-builderxxxxx

.dockerignore (Files that are not considered for image)

tmp logs build
>> docker build \[githubhttp]
>> docker build \[githubhttp]#<branch>
>> docker build \[githubhttp]:<folder>
>> docker build -f Dockerfile.dev \[githubhttp]

Build Cache
--(Dockerfile)--

FROM Ubuntu (CACHED)

RUN //... (CACHED)

COPY . /app/my-custom-app (CACHED)

1. Compare instructions in Dockerfile (flow)
2. Compare checksums of files in ADD or COPY

COPY VS ADD
--(Dockerfile)--

FROM Ubuntu

RUN //...

COPY . /app/my-custom-app

--(Dockerfile)--

FROM Ubuntu

RUN //...

1. ADD app.tar.gz /app //Descompactar arquivos automaticamente
2. ADD http://site.com/app.tar.gz /app //Pode baixar arquivos de uma URL.

CMD VS ENTRYPOINT

>> docker run ubuntu

>> docker ps 

\--(Dockerfile)--

FROM Ubuntu

RUN //...

ENTRYPOINT \["sleep"]

CMD \["10"]



docker run minha-imagem sleep 5



BASE VS PARENT IMAGE

\--(Dockerfile)--

FROM scratch //Base

FROM debian:buster-slim //Parent

FROM httpd



Multi Stage Builds

1\. Build

\--(Dockerfile - builder)--

FROM node

COPY . .

RUN npm install

RUN npm run build

>> docker build -t builder .



2\. Extract build from first image

>> docker container create --name builder builder

>> docker container cp builder:dist ./dist

>> docker container rm -f builder



3\.

\--(Dockerfile)--

FROM nginx

COPY dist /user/share/nginx/html

CMD \["nginx", "-g", "daemon off"]

>> docker build -t my-app





(Example 1)--(Dockerfile)--(1, 2, 3 in one dockerfile)--

FROM node

COPY . .

RUN npm install

RUN npm run build



FROM nginx

COPY --from=0 dist /user/share/nginx/html

CMD \["nginx", "-g", "daemon off"]



(Example 2)--(Dockerfile)--(1, 2, 3 in one dockerfile)--

FROM node AS builder

COPY . .

RUN npm install

RUN npm run build



FROM nginx

COPY --from=builder dist /user/share/nginx/html

CMD \["nginx", "-g", "daemon off"]



Dockerfilte - Best Practices

1. Modular (Each image in only one dockerfile)
2. Persist State (Persist state in a volume)
3. Slim/Minimal Images 
4. Create slim/minimal images
5. Find an official minimal image that exists
6. Only install necessary packages
7. Maintain different images for different enviroments
8. Use multi-stage builds to create lean production ready images
9. Avoid sending unwanted files to the build context

