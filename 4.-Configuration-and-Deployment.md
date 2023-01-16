###  **_Download configuration files of registered platform’s L2 Cloud services._**

The next step is to download the necessary configuration for your deployment of the symbIoTe L2-compliance Cloud services. When opening the panel of the platform registered, as shown in the previous section, you can download the platform’s configuration files by clicking on the **Get Configuration button** and entering some details as will be explained below. Hence, a .zip file will be downloaded that contains platform configuration properties which simplify the services configuration process.

When pressing the **Get Configuration** button, a configuration form is displayed (see the figure below).
Fill the mandatory fields:
* Platform Admin Username.
* Platform Admin Password.
And set 
* Type: No.
* Deployment Type: Docker.
* Compliance Level: L2
The optional fields can be left with their default values or you can set any other value that is necessary for the registered L2 cloud platform.
Press the **Get Configuration** button to download the **configuration.zip** file. 


### _Create folder for your deployment and configure necessary property files_
* Create a folder for your deployment, e.g. shapesL2-cloud:

  mkdir shapesL2-cloud

* Change to that directory:
  e.g. **cd shapesL2-cloud**
* Unzip in shapesL2-cloud folder the downloaded configuration.zip file. 
* Enter the CloudConfigProperties directory.
  In _CloudConfigProperties/application.properties_ file set URLs of the interworking interfaces. There are two kinds of interworking interfaces at symbIoTe Core:
* *  _coreInterface_ serves northbound traffic coming from 3rd parties (e.g. applications searching for resources): **symbIoTe.core.interface.url** = https://symbiote-core.intracom-telecom.com//coreInterface
* *  _cloudCoreInterface_ serves southbound traffic coming from IoT platforms (e.g. applications) running at the symbIoTe cloud: **symbIoTe.core.cloud.interface.url** = [https://symbiote-core.intracom-telecom.com/cloudCoreInterface](https://intracom-core.symbiote-h2020.eu/cloudCoreInterface)
* Enter the shapesL2-cloud directory.
* In _AuthenticationAuthorizationManager/cert.properties_ set the address of the symbIoTe core AAM (available through the _coreInterface_):
**coreAAMAddress** = [https://symbiote-core.intracom-telecom.com/coreInterface](https://intracom-core.symbiote-h2020.eu/coreInterface)

### _Commit the changes_
Inside the CloudConfigProperties directory execute the following commands:
**rm -r .git**

**git init**

**git config user.email [you@example.com](mailto:you@example.com)**

**git config user.name "Your User Name"**

**git add .**

**git commit -m "Your platform’s name"**

### **_Configure the docker proxy (if proxy is used at your premises)_**

`mkdir /etc/systemd/system/docker.service.d`

`nano /etc/systemd/system/docker.service.d/http-proxy.conf`

add the following and save:
[Service]

Environment="HTTP_PROXY=http://{proxyIP}:{port}"

Environment="HTTPS_PROXY=http:// proxyIP:{port} "

Environment="NO_PROXY=localhost,127.0.0.1,{symbiotecoreIP}"

### **_Create a Docker volume to hold settings stored in _CloudConfigProperties_ folder_**

* Enter to the shapesL2-cloud directory.
* Replace the **{docker stack name}** in the next Docker command with your selected Docker stack name (e.g., shapesL2_cloud).
* Inside the shapesL2-cloud directory execute the Docker volume command:
`docker container run --rm -v $PWD/CloudConfigProperties:/source -v {docker stack name} _symbiote-vol-config:/home/CloudConfigProperties -w /source alpine cp -r . /home/CloudConfigProperties/`

### **_Configure the Docker compose files_**

Copy the following Docker compose files into the shapesL2-cloud directory (the Docker compose files to be used can be found in the provided documentation folder):

**docker-compose-swarm-L2.yml **
**docker-compose-prod-swarm-L2.yml** 

In case your deployment (symbIoTe Cloud L2 services) runs behind a proxy then the **docker-compose-swarm-L2.ym**l file must be configured to set the proxy settings. In case of proxy existence, uncomment the lines beginning with: 
* * JAVA_HTTP_PROXY
* * JAVA_HTTPS_PROXY
* * JAVA_NON_PROXY_HOSTS
Set the content of lines (the respective environmental variables for the proxy settings) according to your proxy server setup.

### **_Configuration of NGINX micro-service_**

At the deployed symbIoTe Cloud L2 services docker stack, the NGINX microservice will also run. The NGINX microservice is configured using the **nginx.conf** and **nginx-prod.conf** files that are inside the shapesL2-cloud folder. 
The steps below need to be followed:
* Remove **nginx.conf**, **nginx-prod.conf** and **nginx-ngrok** stored in the **configuration.zip** file.
* Use **nginx.conf** and **nginx-prod.conf** files from provided documentation folder.
* Change the **server_name** setting in **nginx.conf** and **nginx-prod.conf** files: This is the platform name provided during registration such as test-platform. 
* Create **fullchain.pem** and **privkey.pem** certificate files as described in https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX  or by some other provider. In order to install certbot simply use “`sudo apt install certbot`”. For apache plugin use: “`sudo apt install -y certbot python3-certbot-apache`”.

You can also use the certbot command to create a certificate manually with dns validation:
`certbot --manual certonly --preferred-challenges dns -d <domain name> --email <admin email>`

In that case you will be asked to deploy a DNS TXT record under a specific name. After the creation of the certificates, letsencrypt informs the user about the location of the new files.

This is the location where the files have to be copied from. The target location has to be synchronized with the nginx configuration. Normally, it is the nginx-certificates folder, which needs to be created as described next.
* In the **shapesL2-cloud** directory create the folder **nginx-certificates**, where nginx is configured to find **fullchain.pem** and **privkey**.pem files, executing the command:

`mkdir nginx-certificates`

Copy the created **fullchain.pem** and **privkey.pem** certificate files to **nginx-certificates** folder (alternatively symbolic links can be used):

`sudo cp /etc/letsencrypt/live/{your domain}/fullchain.pem nginx-certificates/`

`sudo cp /etc/letsencrypt/live/{your domain}/privkey.pem nginx-certificates/`

`sudo chown -R {user}:{group} nginx-certificates`


### **_Run symbIoTe L2 Cloud services as a Docker stack_**

Follow the next steps to deploy symbIoTe Cloud L2 as a Docker stack.
* Enter to the **shapesL2-cloud** directory.
* Run **docker swarm init** if the node is not a swarm manager. We use the swarm mode so that secrets are encrypted during transit and at rest. Docker secrets are only available to swarm services and not to standalone containers. 
* Run `docker stack deploy -c docker-compose-swarm-L2.yml   -c docker-compose-prod-swarm-L2.yml {docker stack name}`
_{docker stack name}_ is the name of the service stack to be used.
* Now you can run **docker stack ls** to list the stack and check the number of services used.
* After a few seconds run **docker ps** to check the list of micro services running in the {docker stack name} stack.
* Run **docker image ls** to check that all images have been created. It may take a while to pull all the images from Docker Hub for the first time. Docker service ls to list the services and check their status. Wait until the actual number of tasks (replicas) for each service is not 0. 
* Run** docker logs <container id> -f **to get access to and follow the logs of a service. A component is ready when a message similar to 'Started in 105.045 seconds (JVM running for 112.933)' appears in the logs of the container.
* Run **docker stack rm {docker stack name}** to stop the application and remove the service stack. Services, networks, and secrets associated with the stack will be removed.
* You can run **docker swarm leave --force** to leave the swarm.

