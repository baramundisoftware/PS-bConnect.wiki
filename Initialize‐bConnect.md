Initialize the module with all necessary information.
# Parameters
`-Server <Hostname>`  
Hostname/FQDN/IP of the baramundi Management Server.

`-Port <Port>`  
Port on which bConnect is listening (default: 443).

`-Credentials <PSCredential>`  
[PSCredential](https://docs.microsoft.com/en-us/dotnet/api/system.management.automation.pscredential) object with permissions in the bMS.  
You can create credentials with [Get-Credential](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-credential).

`-AcceptSelfSignedCertificate`  
Switch to ignore untrusted certificates.

# Example
    $apiCred = Get-Credential -Message "bConnect" -UserName "user@domain.local"
    Initialize-bConnect -Server "SRV-BARAMUNDI" -Credentials $apiCred