### First Steps:

* Download this [file](https://github.com/belowaverage-org/SuperADD/blob/master/Scripts/Start-Join.ps1).
* Place the Start-Join.ps1 file in the SuperADD Directory on your Deployment Share.

### Paste this code in ts.xml after the SuperADD sequence group.
```xml
<group expand="true" name="SuperADD - Delay Domain Join" description="This group will decide weather or not to delay a domain join based on SuperADD's outcome." disable="false" continueOnError="false">
    <action />
    <condition></condition>
    <step type="SMS_TaskSequence_SetVariableAction" name="Set DelayJoinDomain" description="" disable="false" continueOnError="false" successCodeList="0 3010">
      <defaultVarList>
        <variable name="VariableName" property="VariableName">DelayJoinDomain</variable>
        <variable name="VariableValue" property="VariableValue">%JoinDomain%</variable>
      </defaultVarList>
      <action>cscript.exe "%SCRIPTROOT%\ZTISetVariable.wsf"</action>
    </step>
    <step type="SMS_TaskSequence_SetVariableAction" name="Clear JoinDomain" description="" disable="false" continueOnError="false" successCodeList="0 3010">
      <defaultVarList>
        <variable name="VariableName" property="VariableName">JoinDomain</variable>
        <variable name="VariableValue" property="VariableValue"></variable>
      </defaultVarList>
      <action>cscript.exe "%SCRIPTROOT%\ZTISetVariable.wsf"</action>
    </step>
  </group>
```
### Paste this code in ts.xml as the last step in the task sequence.
```xml
<step type="BDD_RunPowerShellAction" name="SuperADD - Start Join &amp; Reboot" description="This item will wait for MDT to exit, start another process that clears all NET connections, joins the PC to the domain and re-boots the PC." disable="false" continueOnError="false" successCodeList="0 3010">
    <defaultVarList>
      <variable name="ScriptName" property="ScriptName">%DeployDrive%\SuperADD\Start-Join.ps1</variable>
      <variable name="Parameters" property="Parameters">-DomainName "%DelayJoinDomain%" -ComputerName "%OSDComputerName%" -UserName "%DomainAdmin%" -Password "%DomainAdminPassword%"</variable>
      <variable name="PackageID" property="PackageID"></variable>
    </defaultVarList>
    <action>cscript.exe "%SCRIPTROOT%\ZTIPowerShell.wsf</action>
    <condition></condition>
  </step>
```

### Don't Forget

* Double check the ScriptName in the XML above to make sure the path is correct.