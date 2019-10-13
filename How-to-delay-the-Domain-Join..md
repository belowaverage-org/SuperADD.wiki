### First Steps:

* Download this [file](https://github.com/belowaverage-org/SuperADD/blob/master/Scripts/Add-Computer.ps1).
* Place the Add-Computer.ps1 file in the SuperADD Directory in your Deployment Share.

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
### Paste this code in ts.xml later in the task sequence when you are ready to join the computer.
```xml
<step type="BDD_RunPowerShellAction" name="SuperADD - Join Domain" description="This item will join the computer to the domain. This is used when delaying a domain join." disable="false" continueOnError="true" successCodeList="0 3010">
  <defaultVarList>
    <variable name="ScriptName" property="ScriptName">%DeployDrive%\SuperADD\Add-Computer.ps1</variable>
    <variable name="Parameters" property="Parameters">-Base64 -DomainName "%DelayJoinDomain%" -ComputerName "%OSDComputerName%" -UserName "%DomainAdmin%" -Password "%DomainAdminPassword%"</variable>
    <variable name="PackageID" property="PackageID"></variable>
  </defaultVarList>
  <action>cscript.exe "%SCRIPTROOT%\ZTIPowerShell.wsf</action>
  <condition></condition>
</step>
```

### Don't Forget

* Double check the ScriptName in the XML above to make sure the path is correct.