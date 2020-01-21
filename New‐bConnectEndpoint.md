Create a new endpoint.
# Parameters
`-Type`  
Enum bConnectEndpointType.

`-DisplayName`  
DisplayName of the new endpoint. This is also used as hostname for Windows-Endpoints.

`-GroupGuid`  
Valid GUID of the target OU (default: "Logical Group").

`-PrimaryUser`  
Primary user of this endpoint. Mandatory for WindowsPhone-Endpoints.

# Output
Array of NewEndpoint (see bConnect documentation for more details).

# Example
    New-bConnectEndpoint -Type WindowsEndpoint -DisplayName "WindowsClient1"