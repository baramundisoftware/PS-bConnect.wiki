Get specified endpoint or all endpoints in given OrgUnit
# Parameters
`-EndpointGuid <GUID>`  
Valid GUID of a endpoint.

`-OrgUnitGuid <GUID>`  
Valid GUID of an OrgUnit.

`-Username <Username>`  
Valid Username.

`-PubKey`  
If set, the result contains the associated public keys.

`-InstalledSoftware`  
If set, the result contains a list of installed software.

`-SnmpData`  
If set, the result contains the associated snmp data.

# Output
Array of Endpoint (see bConnect documentation for more details).

# Example
    Get-bConnectEndpoint -EndpointGuid "3983FAA9-DE26-4948-B375-B1CF635BA26B"
    Get-bConnectEndpoint -Username "jdoe@bartoso.com" -InstalledSoftware