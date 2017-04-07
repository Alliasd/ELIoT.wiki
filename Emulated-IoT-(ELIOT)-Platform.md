Emulated IoT platform for testing purposes. Here you can find information about the status of the project and more detailed instructions about the usage of ELIOT.

## Table of Contents

1. [Status](#Status)
2. [Setup Docker](#Docker)
3. [LWM2M Server](#Server)
4. [LWM2M Clients](#Client)
5. [Multi-host environment with Swarm](#Swarm)

<a name="Status"></a>
## Status

The Emulated IoT (ELIOT) platform implements CoAP and LWM2M interfaces for device management of emulated IoT devices. Currently the module is still missing DTLS security and ObjLnk data format support. It is based on libraries, [coap-node](https://github.com/PeterEB/coap-node) and [Leshan](https://github.com/eclipse/leshan).

**Leshan**

Leshan-based LWM2M server is used for the device management. It provides a simple web user interface for interacting with the clients (devices). More information about the Leshan server demo can be found from: https://github.com/eclipse/leshan. Follow the instructions, if you wish to run the demo server locally without Docker.

**Coap-node**

LWM2M Clients are implemented using coap-node library. APIs and more information can be found from: https://github.com/PeterEB/coap-node

The library is slightly modified to support java-based Leshan demo server and docker containers. Also new functionalities are added. This fork of the library can be found from:
https://github.com/Alliasd/coap-node

The edits to the original are the following:

1. Function *CoapNode.prototype._updateNetInfo()* is used to find network information of the client, such as IP address, MAC address and port number. However, inside a Docker container the network module can't find any active networks and the registration fails. Thus, a new function called *network.get_interfaces_list(callback)* is added to find the **network information inside a container**.

2. To support **Create** operation, function *CoapNode.prototype.createInst(oid, iid, value, callback)* is implemented. It creates a new object instance with defined resources. Also a corresponding request handler *serverCreateHandler(cn, req, rsp)* is implemented.

3. To support **Delete** operation, a request handler *serverDeleteHandler(cn, req, rsp)* is implemented. It deletes the requested object instance.

4. **Multicast** functionality is added. Hence, a function *CoapNode.prototype.multicast(path, method, value, callback)* is created. Also a function *startMultiListener(cn, callback)* is created to make the clients to listen the multicast address. One condition is also added to *CoapNode.prototype.request(reqObj, ownAgent, callback)* function.

5. Function *CoapNode.prototype._enableReport(oid, iid, rid, rsp, callback)* is modified to support **observation** with Leshan.

6. **Bootstrapping** interface is implemented by adding a function *CoapNode.prototype.bootstrap(ip, port, callback)*. When bootstrap mode is used, client (device) sends a bootstrap request to the LWM2M Bootstrap Server and after the procedure is finnished, it registers to the LWM2M Server. A corresponding *serverBsHandler(cn, req, rsp)* is implemented to handle coming requests from the LWM2M BS Server.

7. **TLV encoding/decoding** support is added with functions *cutils.encodeTLV(basePath, value)*, *cutils.encodeTLVValue(basePath, value)* and *cutils.decodeTLV(basePath, value)*.

&nbsp;

<a name="Docker"></a>
## Setup Docker

For the basic usage you need just Docker. If you want to run multiple clients, you may want to use docker-compose and if you want to play with  Docker on virtual hosts, you have older versions of Windows/Mac or want to create Swarm clusters, you can install Docker Machine.

1. Install Docker:

   **Linux:** Install [Docker Engine on Linux](https://docs.docker.com/engine/installation/) by following the instructions guide and you are good to go!

   **Windows:** Install [Docker for Windows](https://docs.docker.com/docker-for-windows/) for Windows 10 Pro, Education or Enterprise.

   **MacOS:** Install [Docker for Mac](https://docs.docker.com/docker-for-mac/install/) for OS X El Capitan 10.11 or newer macOS release running on a 2010 or newer Mac, with Intel’s hardware support for MMU virtualization.

2. Install [Docker-Compose](https://docs.docker.com/compose/install/).

3. Install [Docker Machine](https://docs.docker.com/machine/install-machine/).

&nbsp;

<a name="Server"></a>
## Set up LWM2M Server

For running Leshan on Docker, we use Docker image called corfr/leshan. It provides both LWM2M Server and LWM2M Bootstrap Server.

**Run the LWM2M Server:**

`docker run --rm -ti --name ms corfr/leshan `

Example output of running the LWM2M Server:

 ```
 $ docker run --rm -ti --name ms corfr/leshan
 + SERVICE=server
 + java -jar ./leshan-server-demo.jar
 Feb 23, 2017 9:57:02 AM org.eclipse.californium.core.network.config.NetworkConfig createStandardWithFile
 INFO: Storing standard properties in file Californium.properties
 Feb 23, 2017 9:57:02 AM org.eclipse.californium.core.CoapServer start
 INFO: Starting server
 Feb 23, 2017 9:57:02 AM org.eclipse.californium.core.network.CoapEndpoint start
 INFO: Starting endpoint at 0.0.0.0/0.0.0.0:5683
 Feb 23, 2017 9:57:02 AM org.eclipse.californium.core.network.CoapEndpoint start
 INFO: Starting endpoint at 0.0.0.0/0.0.0.0:5684
 Feb 23, 2017 9:57:02 AM org.eclipse.californium.scandium.DTLSConnector start
 INFO: DTLS connector listening on [0.0.0.0/0.0.0.0:5684] with MTU [1,280] using (inbound) datagram buffer size [16,474 bytes]
 2017-02-23 09:57:02,124 INFO LeshanServer - LWM2M server started at coap://0.0.0.0/0.0.0.0:5683, coaps://0.0.0.0/0.0.0.0:5684.
 2017-02-23 09:57:02,214 INFO LeshanServerDemo - Web server started at http://172.17.0.2:8080/.

 ```
The output tells you the address of the Leshan Web UI. However, depending on the Docker setup, the correct address may be the machine address localhost:8080.

**Run the LWM2M Bootstrap Server:**

`docker run --rm -ti --name bss --link ms corfr/leshan bootstrap`

&nbsp;

<a name="Client"></a>
## Set up the LWM2M Clients (devices)

By default ELIOT uses a public image called alliasd/eliot. If you want to build and run new devices on this platform, you need to build a new image. Use Docker-Compose to scale the amount of devices. It uses "docker-compose.yml" file to configure the clients with the correct javascript files and IP addresses. You can modify the file, if you want to add new devices (services).

**Pull the ELIOT image or build your own**:

`docker pull alliasd/eliot`

`docker build -t <image_name> .`

**Run the clients**:

Without Bootstrap Server:

`docker run -it --link ms <image_name> <jsfile_name> ms [OPTIONS]`

With Bootstrap Server:

`docker run -it --link bss --link ms <image_name> <jsfile_name> bss [OPTIONS]`

```
JS-files:
- presence.js
- weather.js
- light_control.js
- radiator.js
```

```
Options:
-b          Bootstrap mode
-t          Real Weather data (only WeatherObserver)
```

Example output:
```
$ docker run -it --link bss --link ms alliasd/eliot weather.js bss -b
bootstrapped
Sensor with random data
registered
```

**Note**: instead of using the name ms/bss you can use the IP address without the --link flags.

**Run multiple clients with docker-compose**:

`docker-compose up`

`docker-compose scale weather=X presence=X radiator=X light=X`

&nbsp;

<a name="Swarm"></a>
## Multi-host environment with Swarm

Swarm is useful, when you want to run ELIOT across multiple machines. Follow the instructions to setup Swarm on Linux or Windows.

**Set up Hyper-V driver on Windows**

If you are using Docker for Windows, Hyper-V driver needs to be setup first. If you arre using Linux, skip this step.

1. Check that Hyper-V is enabled
   * On search bar type "turn windows features on or off" and select that item
   * Enable Hyper-V from the list (if not enabled already)
2. Set up a new external network switch
   * Open **Hyper-V manager**.
   * Select the Virtual Switch Manager on the Actions panel.
   * Set up a new external network switch with a name of your choosing.
3. Reboot

**Create a virtual machine**

If you want to have multiple nodes on the **Linux** host, spin up virtual machines:

`docker-machine create -d <driver> <node_name>`

If you are using **Windows**, follow these steps:

1. Create a machine with the following command and use the Hyper-V driver and the virtual switch created before:

   `docker-machine create -d hyperv --hyperv-virtual-switch <switch_name> <node_name>`

   Example of creating a machine called my-vm:
    ```
    PS C:\WINDOWS\system32> docker-machine create -d hyperv --hyperv-virtual-switch my-vmswitch my-vm
    Running pre-create checks...
    Creating machine...
    (my-vm) Copying C:\Users\Alli\.docker\machine\cache\boot2docker.iso to C:\Users\Alli\.docker\machine\machines\my-vm\boot2docker.iso...
    (my-vm) Creating SSH key...
    (my-vm) Creating VM...
    (my-vm) Using switch "my-vmswitch"
    (my-vm) Creating VHD
    (my-vm) Starting VM...
    (my-vm) Waiting for host to start...
    Waiting for machine to be running, this may take a few minutes...
    Detecting operating system of created instance...
    Waiting for SSH to be available...
    Detecting the provisioner...
    Provisioning with boot2docker...
    Copying certs to the local machine directory...
    Copying certs to the remote machine...
    Setting Docker configuration on the remote daemon...
    Checking connection to Docker...
    Docker is up and running!
    To see how to connect your Docker Client to the Docker Engine running on this virtual machine, run: C:\Program Files\Docker\Docker\Resources\bin\
    docker-machine.exe env my-vm
    ```

2. Get the environment commands for your new VM:

   `docker-machine env <node_name>`

    Example of the output:
    ```
    PS C:\WINDOWS\system32> docker-machine env my-vm
    $Env:DOCKER_TLS_VERIFY = "1"
    $Env:DOCKER_HOST = "tcp://192.168.43.149:2376"
    $Env:DOCKER_CERT_PATH = "C:\Users\Alli\.docker\machine\machines\my-vm"
    $Env:DOCKER_MACHINE_NAME = "my-vm"
    $Env:COMPOSE_CONVERT_WINDOWS_PATHS = "true"
    # Run this command to configure your shell:
    # & "C:\Program Files\Docker\Docker\Resources\bin\docker-machine.exe" env my-vm | Invoke-Expression
    ```

3. Connect your shell to the new machine:

   `& "C:\Program Files\Docker\Docker\Resources\bin\docker-machine.exe" env my-vm | Invoke-Expression`

4. Repeat the previous steps to create multiple machines.

**Get the IP address for the manager node**

1. Connect to your manager node with ssh:

   `docker-machine ssh <node_name>`

2. Check the address of the docker machine:

   `docker-machine ip <node_name>`

**Create a swarm**

1. Initialize a swarm with the following command on the manager node:

   `docker swarm init --advertise-addr <MANAGER-IP>`

   An Example to create a manager node called manager:
   ```
   $ docker swarm init --advertise-addr 192.168.10.63
   Swarm initialized: current node (d2zln25n3g7g7f7xpt9tl209q) is now a manager.

   To add a worker to this swarm, run the following command:

      docker swarm join \
      --token SWMTKN-1-2kmjs07xlbg0ssm983lsk5omupgfci6z2epmtvq6iqgbssyxt8-57zc17uyat7yu2yx7acbg5s9h \
      192.168.10.63:2377

   To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
   ```

2. Add worker nodes to the swarm. Run the command produced by the previous step on the worker machines to join the swarm:
    ```
    $ docker swarm join \
      --token  SWMTKN-1-49nj1cmql0jkz5s954yi3oex3nedyz0fb0xx14ie39trti4wxv-8vxv8rssmk743ojnwacrr2e7c \
      192.168.99.100:2377

    This node joined a swarm as a worker.
    ```

**Create an overlay network and add services**

1. Create an overlay network on the manager node to be able to attach multiple services to the same network with the following command:

   `docker network create -d overlay --subnet <subnet> <network_name>`

2. Create a service on the manager node with the following command:

   `docker service create --network <network_name> --replicas <num_of_instances> --name <service_name> -p <port_mapping> <image_name>`

   Example of deploying a service called leshan on the mynet network:

   `docker service create --network mynet --replicas 1 --name leshan -p 8080:8080 corfr/leshan`
