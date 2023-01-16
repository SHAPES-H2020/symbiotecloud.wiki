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