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
  <group expand="true" name="SuperADD - Resume Domain Join" description="Joins the domain after delay domain join group." disable="false" continueOnError="false">
      <action />
      <condition></condition>
      <step type="SMS_TaskSequence_SetVariableAction" name="Clear JoinWorkgroup" description="" disable="false" continueOnError="false" successCodeList="0 3010">
        <defaultVarList>
          <variable name="VariableName" property="VariableName">JoinWorkgroup</variable>
          <variable name="VariableValue" property="VariableValue"></variable>
        </defaultVarList>
        <action>cscript.exe "%SCRIPTROOT%\ZTISetVariable.wsf"</action>
      </step>
      <step type="SMS_TaskSequence_SetVariableAction" name="Set JoinDomain" description="" disable="false" continueOnError="false" successCodeList="0 3010">
        <defaultVarList>
          <variable name="VariableName" property="VariableName">JoinDomain</variable>
          <variable name="VariableValue" property="VariableValue">%DelayJoinDomain%</variable>
        </defaultVarList>
        <action>cscript.exe "%SCRIPTROOT%\ZTISetVariable.wsf"</action>
      </step>
      <step type="BDD_RecoverDomainJoin" name="Join Domain" description="" disable="false" continueOnError="false" runIn="WinPEandFullOS" successCodeList="0 3010">
        <defaultVarList>
          <variable name="DomainErrorRecovery" property="DomainErrorRecovery">Auto</variable>
        </defaultVarList>
        <action>cscript.exe "%SCRIPTROOT%\ZTIDomainJoin.wsf" </action>
      </step>
      <step type="BDD_InstallApplication" name="Add Local / Domain Groups" description="" disable="false" continueOnError="false" runIn="WinPEandFullOS" successCodeList="0 3010">
        <defaultVarList>
          <variable name="ApplicationGUID" property="ApplicationGUID">{ca7db102-2b88-4412-9953-7247579e636b}</variable>
          <variable name="ApplicationSuccessCodes" property="ApplicationSuccessCodes">0 3010</variable>
        </defaultVarList>
        <action>cscript.exe "%SCRIPTROOT%\ZTIApplications.wsf"</action>
      </step>
    </group>
```