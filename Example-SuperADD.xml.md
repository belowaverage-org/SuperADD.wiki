```xml
<?xml version="1.0" encoding="utf-8"?>
<SuperADD>
  <SuperADDServer>http://superadd.ad.contoso.com</SuperADDServer>
  <OrganizationalUnits>
    <OrganizationalUnit>
      <Name>Computers</Name>
      <DistinguishedName>CN=Computers,DC=ad,DC=contoso,DC=com</DistinguishedName>
      <AutoName>CONTOSOPC####</AutoName>
    </OrganizationalUnit>
  </OrganizationalUnits>
  <DescriptionItems>
    <DescriptionItem>
      <Name>Department</Name>
      <Type>List</Type>
      <ListItems>
        <ListItem>Accounting</ListItem>
        <ListItem>Finance</ListItem>
        <ListItem>Human Resources</ListItem>
      </ListItems>
    </DescriptionItem>
    <DescriptionItem>
      <Name>Person / Location</Name>
      <Type>Text</Type>
    </DescriptionItem>
  </DescriptionItems>
</SuperADD>
```