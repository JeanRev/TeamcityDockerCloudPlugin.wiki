# How-To
To use Docker-In-Docker you should start with a Docker image containing the Docker client and, depending on your requirements, the Docker daemon binaries. The [Official TeamCity Agent](https://hub.docker.com/r/jetbrains/teamcity-agent) images already contains both, as well as general instruction on how to use them.

## Docker client only setup
The safest way of using Docker-In-Docker is to bind the Daemon Unix Domain socket to the container, or to remotely access a Daemon using TCP sockets.

To bind the Daemon Unix socket, simply add it to the list of volumes in the image settings:
![Binding the Daemon Unix Domain socket](https://tc.var.run/vr_static/bind_docker_socket.png)

Connecting to a remote Deamon with TCP is usually straightforward (unless you have some specific network setup, and/or TLS enabled sockets).

## Docker client and daemon setup
Starting a Docker daemon inside a Docker container is something you should consider very carefully. Several things may not work as you expect, as detailed in this [blog post](https://jpetazzo.github.io/2015/09/03/do-not-use-docker-in-docker-for-ci) (a must-read) from a Docker contributor.

If you really want to go this way, the corresponding setup is nevertheless relatively simple using the official TeamCity agent images:
- Enable the privileged flag.

    ![Setting the Docker-In-Docker environment variable.](https://tc.var.run/vr_static/set_privileged_flag.png)
- Activate the startup of the daemon by setting the `DOCKER_IN_DOCKER` environment variable to the value _start_.

    ![Setting the Docker-In-Docker environment variable.](https://tc.var.run/vr_static/start_daemon_env.png)

And you should be good to go...