[[Docker]]

##### Containers : 
	lightWeight standalone packages :
		Application code 
		dependencies 
		Runtime env
	*Ensuring consistency in all env*

##### Origin & Evolution of containers

early concepts :
	chroot (unix) -> isolated file systems
	FreeBSD jails -> process isolation

Modern ways :
	Docker 
		simplified :
			packaging 
			deployment
			scaling
		enables cd/cd pipelines
		faster deployment 
		env consistency

##### Container runtime 

It's a container running software which runs containers and manages lifecycles 
	ex: *containerd and runc* 
function : 
	pull image -> create container -> exec process

#####  Process isolation and **Namespaces**

| Namespace | Purpose                     |
| --------- | --------------------------- |
| PID       | Process isolation           |
| NET       | Network isolation           |
| MNT       | Filesystem isolation        |
| UTS       | Hostname isolation          |
| IPC       | Inter-process communication |
| USER      | User permissions            |

- > each container behaves like its own system

##### C groups or control groups

they limit and monitor resource usage 
	cpu
	memory
	disk i/o

prevents
	resource hogging
	system crashes

##### Containers images and layers

Images 
	Read only templates for containers 

Layers
	Built incrementally 
	`Base OS → Dependencies → App Code → Config`


##### Image registries and distributions

Registry 
	A storage system for containers
Type
	public : docker hub
	private : enterprise registry

Docker arch 
	`Client → Docker Daemon → Containers
        ↓
		`Registry`

##### Docker components 
	Docker cli
	Docker Daemon
		Background services
		Manages containers 
	Docker Registry
		Store images 


##### Docker Object Types

| Object    | Description        |
| --------- | ------------------ |
| Image     | Blueprint          |
| Container | Running instance   |
| Network   | Communication      |
| Volume    | Persistent storage |

##### Docker Layering & File system

Docker uses *Union file system*

Concept :
	each layer = can change 
	final container = combined layers 

Final Image=∑Layers

Q. what is docker daemon ?
	Background service managing containers.


