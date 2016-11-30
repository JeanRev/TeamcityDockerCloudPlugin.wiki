### Clean up of agent containers
After a graceful shutdown it is possible that agent containers currently running are not correctly disposed if a lot of cloud agent containers are currently running. This has to do with the way TeamCity enforce some very tight timing constraints when shutting the server down, preventing the clean-up procedure to be finished entirely.

Containers are currently stopped with a timeout of 0 seconds (no delay). But depending on the amount of containers currently running, it cannot be guaranteed that all of them can be successfully stopped and destroyed before the virtual machine exits. The use of daemon thread for the clean-up task currently do not help to prevent this.

### Cloud API integration
Some meta-data related to cloud images managements may not be correctly cleared up, at least in the agent type store (`jetbrains.buildServer.serverSide.agentTypes.AgentTypeStorage`). This may have to do with the fact that our cloud Image IDs are not persistent. To investigate.

### Detection of test agent
When testing container images, the test agent will be available in the _Agents_ tabs upon successful connection. Being in a disabled state this should effectively prevent the test agent to take any build job. However, a more elegant solution would be to reject the agent as soon as it is identified as hosted in a test container (maybe with the help of an agent plugin).