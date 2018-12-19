**Overriding Endpoints in ServiceManifest.xml:**
 
```
<ServiceManifestImport>
<ServiceManifestRef ServiceManifestName="Stateless1Pkg" ServiceManifestVersion="1.0.0" />
<ConfigOverrides />
<ResourceOverrides>
<Endpoints>
<Endpoint Name="ServiceEndpoint" Port="[Port]" Protocol="[Protocol]" Type="[Type]" />
<Endpoint Name="ServiceEndpoint1" Port="[Port1]" Protocol="[Protocol1] "/>
</Endpoints>
</ResourceOverrides>
<Policies>
<EndpointBindingPolicy CertificateRef="TestCert1" EndpointRef="ServiceEndpoint"/>
</Policies>
</ServiceManifestImport>
```
 
**Reverse Proxy**
[https://dzimchuk.net/re-iterating-communication-options-in-service-fabric/](https://dzimchuk.net/re-iterating-communication-options-in-service-fabric/)
[https://medium.com/@Herger/chapter-6-azure-service-fabric-one-cluster-to-rule-them-all-ae18c3950e02](https://medium.com/@Herger/chapter-6-azure-service-fabric-one-cluster-to-rule-them-all-ae18c3950e02)
[https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reverseproxy#uri-format-for-addressing-services-by-using-the-reverse-proxy](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reverseproxy#uri-format-for-addressing-services-by-using-the-reverse-proxy)
[https://stackoverflow.com/questions/44051419/accessing-reverse-proxy-in-service-fabric-local-cluster](https://stackoverflow.com/questions/44051419/accessing-reverse-proxy-in-service-fabric-local-cluster)
[https://stackoverflow.com/questions/38881031/how-to-configure-and-enable-azure-service-fabric-reverse-proxy-for-an-existing-o](https://stackoverflow.com/questions/38881031/how-to-configure-and-enable-azure-service-fabric-reverse-proxy-for-an-existing-o)
https://drunkcoding.net/working-with-service-fabric-reverse-proxy/
 
**Map a Customised Suffix to the Gateway**
https://www.erbrech.com/blog/2017/06/16/Deploying-your-own-gateway-in-Service-Fabric.html
 
**Deploy Stateless to a Different Node**
One node type could have several scale set instances after you turned on autoscaling. You could have more than one node types for one cluster.
https://dajbych.net/service-fabric-endpoints-azure-load-balancer
 
**Swagger Configuration**
Resolve host dynamically
https://github.com/domaindrivendev/Swashbuckle.AspNetCore/issues/380#issuecomment-374711180
 
Static Url
https://github.com/domaindrivendev/Swashbuckle.AspNetCore/issues/662
 
A different swagger framework
https://github.com/Azure/service-fabric-issues/issues/327
 
**ARMClient for Authnetication**
https://www.codit.eu/blog/authenticate-postman-against-azure-service-management-api/
 
Install Chocolatey (Remember to Use Admin) to install ARM Client
https://chocolatey.org/docs/installation
 
Login and get access token
https://github.com/projectKudu/ARMClient/wiki/Login-and-Acquire-Tokens
 
APIM CLI
Create Service Fabric Backend
https://docs.microsoft.com/en-us/rest/api/apimanagement/backend/createorupdate
 
In the build pipeline you need to replace the version number, configure the connection and switch compress package off.
https://github.com/Azure/service-fabric-issues/issues/548
 
You may need to turn on Default Services Upgrade:
https://resources.azure.com/