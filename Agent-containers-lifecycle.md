## Concept
There are two configuration artifacts influencing the life-cycle of the created agent containers:
- The cloud instance termination settings (respectively, the idle timeout and the "_terminate after first build flag_"). They define *when* a cloud instance will be disposed.

![Cloud profile idle settings](https://tc.var.run/vr_static/idle_settings.png)

- The _remove-on-exit_ flag in the Docker image configuration dialog. This define *what* happens when a cloud instance is disposed.

![Cloud profile idle settings](https://tc.var.run/vr_static/rm_on_exit.png)

When the _remove-on-exit_ flag is *not* set the container will transition in a *stopped* state when the corresponding cloud instance is stopped. When the flag is set, the container will be immediately destroyed instead.

## Clean-up of containers
All containers owned by the plugin will be destroyed as soon as the cloud client is disposed. Disposal of the cloud client usually happens in two situations:
- Reconfiguration of the cloud client (after saving the cloud profile).
- Shutdown of the TeamCity server.

## Retrieve managed containers
To get a list from all managed Docker containers, simply go in the _Cloud_ section of the _Agents_ tab.
![Cloud profile idle settings](https://tc.var.run/vr_static/cloud_view.png)

The list of containers can also be queried from the command using label filtering:
```bash
docker ps -as --filter "label=run.var.teamcity.docker.cloud.client_id"
```