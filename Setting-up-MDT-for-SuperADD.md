1. Setup WinPE image to support .NET

![](https://raw.githubusercontent.com/krisdb2009/documentation/master/images/superadd/NET.jpg)

2. Setup MDT to skip the domain join and computer name portion of the wizard.

![](https://raw.githubusercontent.com/krisdb2009/documentation/master/images/superadd/ini.jpg)

3. Update the Deployment Share to rebuild the WinPE image.

4. Insert the XML from [here](https://github.com/belowaverage-org/SuperADD/wiki/Example-ts.xml-steps.-(Task-Sequence-Steps)) to your desired task sequence's ts.xml file.

5. Copy SuperADD.exe to your Deployment Share in a folder at the root called SuperADD. (e.g %DeploymentShare%\SuperADD\SuperADD.exe)

6. Download SuperADDServer from [here](https://github.com/belowaverage-org/SuperADDServer/releases).

7. Copy SuperADDServer to a server or PC that has network access to both the Active Directory domain and the clients you are going to deploy.

8. Extract and run the included vc_redist.x64.exe file.

9. Run the SuperADDServer.bat

10. Configure your SuperADD.xml file on the deployment share. (If there is not XML file, run SuperADD.exe to generate one)
