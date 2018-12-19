**Configuration Overriding:**
Cloud (local) override manifest -> manifest override service -> service config gets injected to class
 
**Fabric client:**
Creates and manages Service Fabric services and other entities.
It is highly recommended that you share Fabric Clients as much as possible. This is because the Fabric Client has multiple optimizations such as caching and batching that you would not be able to fully utilize otherwise.
https://docs.microsoft.com/en-us/dotnet/api/system.fabric.fabricclient?view=azure-dotnet
 
**Repo Url:**
https://github.com/Azure-Samples/service-fabric-dotnet-getting-started
 
**Flow chart:**
1. Need to get the service uri to be able to talk other microservices
serviceUri: fabric:/GettingStartedApplication/StatefulBackendService
 
2. You need to pass the service uri in to locate the relevant partitions and get the key
long partitionKey = ((Int64RangePartitionInformation) partition.PartitionInformation).LowKey
 
3. Construct proxy uri
string proxyUrl = $"http://localhost:{this.configSettings.ReverseProxyPort}/{serviceUri.Replace("fabric:/", "")}/api/values?PartitionKind={partition.PartitionInformation.Kind}&PartitionKey={partitionKey}"
[http://localhost:19081/GettingStartedApplication/StatefulBackendService/api/values?PartitionKind=Int64Range&PartitionKey=-9223372036854775808](http://localhost:19081/GettingStartedApplication/StatefulBackendService/api/values?PartitionKind=Int64Range&PartitionKey=-9223372036854775808)
 
4. Use the http client to make the request
HttpResponseMessage response = await  this.httpClient.GetAsync(proxyUrl);
 
5. Parse the result
 
**Asp.Net.Core Webhost**
ASP.NET Core apps configure and launch a _host_. The host is responsible for app startup and lifetime management. At a minimum, the host configures a server and a request processing pipeline.
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/host/web-host?view=aspnetcore-2.1
 
**Hosting ASP.NET Core in a Reliable Service**
Typically, self-hosted ASP.NET Core applications create a WebHost in an application's entry point, such as the ```static void Main()``` method in ```Program.cs```. In this case, the lifecycle of the WebHost is bound to the lifecycle of the process.
 
However, the application entry point is not the right place to create a WebHost in a Reliable Service, because the application entry point is only used to register a service type with the Service Fabric runtime, so that it may create instances of that service type. The WebHost should be created in a Reliable Service itself. Within the service host process, service instances and/or replicas can go through multiple lifecycles.

 
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reliable-services-communication-aspnetcore
 
WebListenerCommunicationListener
https://docs.microsoft.com/en-us/dotnet/api/microsoft.servicefabric.services.communication.aspnetcore.weblistenercommunicationlistener?view=azure-dotnet
 
KestrelCommunicationListener
https://docs.azure.cn/zh-cn/dotnet/api/microsoft.servicefabric.services.communication.aspnetcore.kestrelcommunicationlistener.-ctor?view=azure-dotnet
they both inherits from AspNetCoreCommunicationListener which conforms to ICommunicationListener
 
**Web Server**
https://whatis.techtarget.com/definition/Web-server
 
Comparing Kestrel Web Server vs IIS
 
IIS does almost everything. Kestrel does as little as possible. Because of this, Kestrel is much faster but also lacks a lot of functionality. I would think of Kestrel as really more of an application server. It is recommended to use another web server in front of it for public web applications. Kestrel is designed to run ASP.NET as fast as possible. It relies on a full fledged web server to do deal with things like security, management, etc.
https://stackify.com/kestrel-web-server-asp-net-core-kestrel-vs-iis/
 
Kestrel Introduction
https://stackify.com/what-is-kestrel-web-server/
When to use weblistener
https://docs.microsoft.com/en-us/aspnet/core/fundamentals/servers/weblistener?view=aspnetcore-1.1
WebListener is a web server for ASP.NET Core that runs only on Windows. It's built on the Http.Sys kernel mode driver. WebListener is an alternative to Kestrel that can be used for direct connection to the Internet without relying on IIS as a reverse proxy server. In fact, WebListener can't be used with IIS or IIS Express, as it isn't compatible with the ASP.NET Core Module.
WebListener is useful for deployments where you need to expose the server directly to the Internet without using IIS.
Because it's built on Http.Sys, WebListener doesn't require a reverse proxy server for protection against attacks. Http.Sys is mature technology that protects against many kinds of attacks and provides the robustness, security, and scalability of a full-featured web server. IIS itself runs as an HTTP listener on top of Http.Sys.
WebListener is also a good choice for internal deployments when you need one of the features it offers that you can't get by using Kestrel.
 
**Difference between proxy server and reverse proxy server**
A pair of simple definition would be
Forward Proxy: Acting on behalf of a requestor (or service consumer)
Reverse Proxy: Acting on behalf of service/content producer.
https://stackoverflow.com/questions/224664/difference-between-proxy-server-and-reverse-proxy-server
 
**Reverse proxy in Azure Service Fabric**
Reverse proxy is a service that runs on every node and handles endpoint resolution, automatic retry, and other connection failures on behalf of client services. Reverse proxy can be configured to apply various policies as it handles requests from client services. Using a reverse proxy allows the client service to use any client-side HTTP communication libraries and does not require special resolution and retry logic in the service.
Reverse proxy exposes one or more endpoints on local node for client services to use for sending requests to other services.

**URI format for addressing services by using the reverse proxy**
http(s)://<Cluster FQDN | internal IP>:Port/<ServiceInstanceName>/<Suffix path>?PartitionKey=<key>&PartitionKind=<partitionkind>&ListenerName=<listenerName>&TargetReplicaSelector=<targetReplicaSelector>&Timeout=<timeout_in_seconds>
 
*http(s):* The reverse proxy can be configured to accept HTTP or HTTPS traffic.
 
*Cluster fully qualified domain name (FQDN) | internal IP*: For external clients, you can configure the reverse proxy so that it is reachable through the cluster domain, such as mycluster.eastus.cloudapp.azure.com. By default, the reverse proxy runs on every node. For internal traffic, the reverse proxy can be reached on localhost or on any internal node IP, such as 10.0.0.1.
 
*Port:* This is the port, such as 19081, that has been specified for the reverse proxy.
 
*ServiceInstanceName:* This is the fully-qualified name of the deployed service instance that you are trying to reach without the "fabric:/" scheme. For example, to reach the fabric:/myapp/myservice/ service, you would use myapp/myservice.
 
The service instance name is case-sensitive. Using a different casing for the service instance name in the URL causes the requests to fail with 404 (Not Found).
 
*Suffix path:* This is the actual URL path, such as myapi/values/add/3
 
*PartitionKey:* For a partitioned service, this is the computed partition key of the partition that you want to reach. Note that this is not the partition ID GUID. This parameter is not required for services that use the singleton partition scheme.
 
*PartitionKind:* This is the service partition scheme. This can be 'Int64Range' or 'Named'. This parameter is not required for services that use the singleton partition scheme.
 
ListenerName The endpoints from the service are of the form {"Endpoints":{"Listener1":"Endpoint1","Listener2":"Endpoint2" ...}}. When the service exposes multiple endpoints, this identifies the endpoint that the client request should be forwarded to. This can be omitted if the service has only one listener.
 
TargetReplicaSelector This specifies how the target replica or instance should be selected.
 
When the target service is stateful, the TargetReplicaSelector can be one of the following: 'PrimaryReplica', 'RandomSecondaryReplica', or 'RandomReplica'. When this parameter is not specified, the default is 'PrimaryReplica'.
 
When the target service is stateless, reverse proxy picks a random instance of the service partition to forward the request to.
 
*Timeout:* This specifies the timeout for the HTTP request created by the reverse proxy to the service on behalf of the client request. The default value is 60 seconds. This is an optional parameter.
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-reverseproxy
 
Partition Key:
https://stackoverflow.com/questions/41558308/finding-partition-key-for-stateful-service-in-azure-service-fabric
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-concepts-partitioning
 
**Reverse proxy is enabled on local clusters but the port configuration can be tricky:**
Reverse proxy appears enabled by default now for local dev cluster. Check ```clusterManifest.xml``` and ```FabricHostSettings.xml``` in C:\SfDevCluster\Data for configured ports. Default is ```19081```.
 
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