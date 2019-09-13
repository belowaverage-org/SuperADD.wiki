1. Setup WinPE image to support .NET

![](https://raw.githubusercontent.com/krisdb2009/documentation/master/images/superadd/NET.jpg)

2. Setup MDT to skip the domain join and computer name portion of the wizard.

![](https://raw.githubusercontent.com/krisdb2009/documentation/master/images/superadd/ini.jpg)

3. Update the Deployment Share to rebuild the WinPE image.

4. Insert the XML from [here](https://github.com/belowaverage-org/SuperADD/wiki/Example-ts.xml-steps.-(Task-Sequence-Steps)) to your desired task sequence's ts.xml file.

5. Copy SuperADD.exe to your Deployment Share in a folder at the root called SuperADD. (e.g %DeploymentShare%\SuperADD\SuperADD.exe)

6. Configure your SuperADD.xml file on the deployment share. (If there is not XML file, run SuperADD.exe to generate one)
