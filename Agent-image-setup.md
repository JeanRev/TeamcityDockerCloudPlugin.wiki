For most use cases, it is recommended to use (or extend) the [official TeamCity agent images](https://hub.docker.com/r/jetbrains/teamcity-agent/). These images are regularly updated, and the Cloud plugin will be able to automatically resolve the version matching your Docker installation.

If your plan to build your own image, the general TeamCity guidelines to install new agent are applicable. The target server URL will be available in the `SERVER_URL` environment variable. The cloud plugin also setup other environment variables allowing to map connected agent to Docker container instances. These environment variables **must** be available to the agent for the plugin to function correctly.

