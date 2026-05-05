[[Docker]]
[[U1-Docker]]

##### Dockerfile core concepts

Important instructions

| Instruction  | Purpose               |
| ------------ | --------------------- |
| `FROM`       | Base image            |
| `RUN`        | Execute commands      |
| `COPY`       | Copy files            |
| `ADD`        | Copy + extra features |
| `CMD`        | Default command       |
| `ENTRYPOINT` | Fixed execution       |
| `WORKDIR`    | Set working directory |
| `ENV`        | Environment variables |
| `EXPOSE`     | Port info             |
| `VOLUME`     | Persistent storage    |

example 
```
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["npm", "start"]
```


##### Docker build process
`docker build -t myapp:v1`

steps: 
	read dockerfile
	exec instructions 
	create layers
	save image

##### Image tagging / Versioning 

`docker tag myapp myapp:v2`

format 
	`image_name : version`

Inspecting image 
	`docker history myapp`
	`dockeer inspect myapp`

##### Docker networking 

Types of networks
	bridge  -  Default network
	host - shares host network
	overlay - multi-host network

port mapping 
	`docker run -p 8080:80 nginx`

	`Host_port : Container_port`

- dns in docker 
- container communicate using container names

linking containers 
	`docker run --link db:database app`

##### Docker storage

volumes vs bind mounts 

| Feature           | Volume | Bind Mount |
| ----------------- | ------ | ---------- |
| Managed by Docker | yes    | no           |
| Host path control | no      | yes        |
| Portability       | High   | Low        |
example
	`docker run -v myvolume:/data app`


- Container share image layers
- Only changes are stored separately 


