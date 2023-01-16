•	Create a folder for your deployment, e.g. shapesL2-cloud:
mkdir shapesL2-cloud
•	Change to that directory: e.g.
cd shapesL2-cloud
•	Unzip in shapesL2-cloud folder the downloaded configuration.zip file. 
•	Enter the CloudConfigProperties directory.
In CloudConfigProperties/application.properties file set URLs of the interworking interfaces. There are two kinds of interworking interfaces at symbIoTe Core:
1.	coreInterface serves northbound traffic coming from 3rd parties (e.g. applications searching for resources):
symbIoTe.core.interface.url = https://symbiote-core.intracom-telecom.com//coreInterface 
2.	cloudCoreInterface serves southbound traffic coming from IoT platforms (e.g. applications) running at the symbIoTe cloud:
symbIoTe.core.cloud.interface.url = [https://symbiote-core.intracom-telecom.com/cloudCoreInterface](https://intracom-core.symbiote-h2020.eu/cloudCoreInterface)
•	Enter the shapesL2-cloud directory.
•	In AuthenticationAuthorizationManager/cert.properties set the address of the symbIoTe core AAM (available through the coreInterface):
coreAAMAddress = [https://symbiote-core.intracom-telecom.com/coreInterface](https://intracom-core.symbiote-h2020.eu/coreInterface)
Commit the changes
Inside the CloudConfigProperties directory execute the following commands:
rm -r .git
git init
git config user.email [you@example.com](mailto:you@example.com)
git config user.name "Your User Name"
git add .
git commit -m "Your platform’s name"