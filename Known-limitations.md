### Startup time of agents
In its current design, this plugin discard all agent containers as soon as the server shut down, or if the plugin  gets reconfigured. This has the advantage to always ensure that all containers are running exactly with the same set of properties, but also imply that the agents are periodically loosing their internal state (such as applied updates).

Periodically destroying agent containers can help build repeatability since the new agent will start from a pristine condition (the plugin can also be configured to aggressively delete containers after every build job). But this will also incur less desirable effects such as longer processing time of build jobs and possible loss of useful meta-data. Some concepts are currently studied to mitigate this issue.

If startup time of agents must be optimized, it is currently advised to build a custom agent image (based on the official one or not) and containing all the assets you require. This image can then be manually started against your TeamCity instance, upgraded, and committed to a new image.
### Clean up of agent containers
After a graceful shutdown it is possible that agent containers currently running are not correctly disposed if a lot of cloud agent containers are currently running. This has to do with the way TeamCity enforce some very tight timing constraints when shutting the server down, preventing the clean-up procedure to be finished entirely.

Containers are currently stopped with a timeout of 0 seconds (no delay). But depending on the amount of containers currently running, it cannot be guaranteed that all of them can be successfully stopped and destroyed before the virtual machine exits. The use of daemon thread for the clean-up task currently do not help to prevent this.

### Cloud API integration
Some meta-data related to cloud images managements may not be correctly cleared up, at least in the agent type store (`jetbrains.buildServer.serverSide.agentTypes.AgentTypeStorage`). This may have to do with the fact that our cloud Image IDs are not persistent. To investigate.

### Detection of test agent
When testing container images, the test agent will be available in the _Agents_ tabs upon successful connection. Being in a disabled state this should effectively prevent the test agent to take any build job. However, a more elegant solution would be to reject the agent as soon as it is identified as hosted in a test container (maybe with the help of an agent plugin).