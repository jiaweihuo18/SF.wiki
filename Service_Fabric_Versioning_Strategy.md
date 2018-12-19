An Azure Service Fabric application is a collection of services. During an upgrade, Service Fabric compares the new [application manifest](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-application-and-service-manifests) with the previous version and determines which services in the application require updates. Service Fabric compares the version numbers in the service manifests with the version numbers in the previous version. If a service has not changed, that service is not upgraded.
 
In a rolling application upgrade, the upgrade is performed in stages. At each stage, the upgrade is applied to a subset of nodes in the cluster, called an update domain. As a result, the application remains available throughout the upgrade. During the upgrade, the cluster may contain a mix of the old and new versions.
 
Update domains are specified in the cluster manifest when you configure the cluster. Update domains do not receive updates in a particular order. An update domain is a logical unit of deployment for an application. Update domains allow the services to remain at high availability during an upgrade.
 
Non-rolling upgrades are possible if the upgrade is applied to all nodes in the cluster, which is the case when the application has only one update domain. This approach is not recommended, since the service goes down and isn't available at the time of upgrade. Additionally, Azure doesn't provide any guarantees when a cluster is set up with only one update domain.
 
Health policies and checks during upgrade by Service Fabric are service and application agnostic. That is, no service-specific tests are done. For example, your service might have a throughput requirement, but Service Fabric does not have the information to check throughput. Refer to the [health articles](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-health-introduction) for the checks that are performed. The checks that happen during an upgrade include tests for whether the application package was copied correctly, whether the instance was started, and so on.
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-application-upgrade-tutorial
https://alexandrebrisebois.wordpress.com/2014/08/11/how-do-you-version-components-and-services/
 
**Describing a service fabric cluster**
 
The Service Fabric Cluster Resource Manager provides several mechanisms for describing a cluster. During runtime, the Cluster Resource Manager uses this information to ensure high availability of the services running in the cluster.
 
**Cluster Resource Manager**
 
1. Fault domain
 
2. Upgrade domain
 
3. Node properties
 
4. Node capacities
 
**Fault domain:**
 
A Fault Domain is any area of coordinated failure. A single machine is a Fault Domain (since it can fail on its own for various reasons, from power supply failures to drive failures to bad NIC firmware). Machines connected to the same Ethernet switch are in the same Fault Domain, as are machines sharing a single source of power or in a single location. Since it's natural for hardware faults to overlap, Fault Domains are inherently hierarchal and are represented as URIs in Service Fabric.
 
**Upgrade Domain:**
 
Upgrade Domains are another feature that helps the Service Fabric Cluster Resource Manager understand the layout of the cluster. Upgrade Domains define sets of nodes that are upgraded at the same time. Upgrade Domains help the Cluster Resource Manager understand and orchestrate management operations like upgrades.
 
More Upgrade Domains generally allow you to run your nodes at higher utilization, since you need less reserved capacity. The same is true for Fault Domains.
 
The downside of having many Upgrade Domains is that upgrades tend to take longer. Service Fabric waits a short period of time after an Upgrade Domain is completed and performs checks before starting to upgrade the next one. These delays enable detecting issues introduced by the upgrade before the upgrade proceeds. The tradeoff is acceptable because it prevents bad changes from affecting too much of the service at a time.
 
Too few Upgrade Domains has many negative side effects – while each individual Upgrade Domain is down and being upgraded a large portion of your overall capacity is unavailable
 
VM is basically a node and you get to choose SLA for it. You suppose to have more than one node for each one of the services to be able to handle the traffic and load balancing. Logistically, it will be one fault domain and several upgrade domain and service fabric should be able to handle it automatically.
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-cluster-resource-manager-cluster-description
https://blogs.msdn.microsoft.com/plankytronixx/2015/05/01/azure-exam-prep-fault-domains-and-update-domains/
 
**Fabric upgrade behavior during automatic upgrades**
 
During this phase, the upgrades proceed one upgrade domain at a time, and the applications that were running in the cluster continue to run without any downtime. The cluster health policies (a combination of node health and the health all the applications running in the cluster) are adhered to during the upgrade.
 
If the cluster health policies are not met, the upgrade is rolled back. Then an email is sent to the owner of the subscription. The email contains the following information:
 
*Notification that we had to roll back a cluster upgrade.
 
*Suggested remedial actions, if any.
 
*The number of days (n) until we execute Phase 2.
 
We try to execute the same upgrade a few more times in case any upgrades failed for infrastructure reasons. After the n days from the date the email was sent, we proceed to Phase 2.
 
If the cluster health policies are met, the upgrade is considered successful and marked complete. This can happen during the initial upgrade or any of the upgrade reruns in this phase. There is no email confirmation of a successful run. This is to avoid sending you too many emails--receiving an email should be seen as an exception to normal. We expect most of the cluster upgrades to succeed without impacting your application availability.
 
You could customize health policies on clusters and there are three stages service fabric will go through:
 
1. All health policy and no down time
 
2. Only default health policy and no down time
 
3. Upgrade but don’t guarantee the success so may be down time
 
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-cluster-upgrade
 
**Upgrade Modes**
 
The mode that we recommend for application upgrade is the monitored mode, which is the commonly used mode. Monitored mode performs the upgrade on one update domain, and if all health checks pass (per the policy specified), moves on to the next update domain automatically. If health checks fail and/or time-outs are reached, the upgrade is either rolled back for the update domain, or the mode is changed to unmonitored manual. You can configure the upgrade to choose one of those two modes for failed upgrades.
 
Unmonitored manual mode needs manual intervention after every upgrade on an update domain, to kick off the upgrade on the next update domain. No Service Fabric health checks are performed. The administrator performs the health or status checks before starting the upgrade in the next update domain.
 
https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-application-upgrade
 
**Application getting stuck in rolling upgrade state**
https://github.com/Azure/service-fabric-issues/issues/1279