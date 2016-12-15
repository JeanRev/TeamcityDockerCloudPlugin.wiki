For most use cases, it is recommended to use (or extend) the [official TeamCity agent images](https://hub.docker.com/r/jetbrains/teamcity-agent/). These images are regularly updated, and the Cloud plugin will be able to automatically resolve the version matching your Docker installation.

If your plan to build your own image, the general TeamCity guidelines to install new agents are applicable. The target server URL will be available in the `SERVER_URL` environment variable and will need to be set as agent property during your image startup procedure.

The cloud plugin will also set other environment variables when creating containers, in order to map them with connected agents. These environment variables **must** be visible to the agent for the plugin to function correctly.

