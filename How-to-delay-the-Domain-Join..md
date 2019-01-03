### Paste this code in ts.xml after the SuperADD sequence group.
```xml
<group expand="false" name="SuperADD - Delay Domain Join" description="This group will decide weather or not to delay a domain join based on SuperADD's outcome." disable="false" continueOnError="false">
    <action />
    <condition>
      <expression type="SMS_TaskSequence_VariableConditionExpression">
        <variable name="Variable">JoinDomain</variable>
        <variable name="Operator">notEquals</variable>
        <variable name="Value">""</variable>
      </expression>
    </condition>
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
    <step type="SMS_TaskSequence_SetVariableAction" name="Set JoinWorkgroup" description="" disable="false" continueOnError="false" successCodeList="0 3010">
      <defaultVarList>
        <variable name="VariableName" property="VariableName">JoinWorkgroup</variable>
        <variable name="VariableValue" property="VariableValue">WORKGROUP</variable>
      </defaultVarList>
      <action>cscript.exe "%SCRIPTROOT%\ZTISetVariable.wsf"</action>
    </step>
  </group>
```
### Paste this code in ts.xml later in the task sequence when you are ready to join the computer.
```xml
  <group expand="false" name="SuperADD - Resume Domain Join" description="Joins the domain after delay domain join group." disable="false" continueOnError="false">
    <action />
    <condition>
      <expression type="SMS_TaskSequence_VariableConditionExpression">
        <variable name="Variable">DelayJoinDomain</variable>
        <variable name="Operator">exists</variable>
        <variable name="Value"></variable>
      </expression>
    </condition>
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
  </group>
```