## Synchronization with Docker
Synchronization between the cloud client and the Docker daemon is done at regular interval (currently, every 30 seconds).

The synchronization involves exactly one Docker command independently from the number of managed containers. Upon each synchronization, the following operations are performed:
- **Health checks:**
  - Verify that the Docker daemon is available. If no connection can be made with the Daemon the cloud client will be put in error state.
  - Verify that the state (_started_, _stopped_, etc.) of every cloud agent instance correlates with the state of their related container. If a problem is detected (for example, if a container exited prematurely), the corresponding instance will be put in error state.
- **Cleanup of orphaned containers:** containers that are related to the current cloud client, with no corresponding cloud agent instance, will be destroyed. This may happens for example if some containers were not disposed correctly upon server shutdown. 
- **Cleanup of cloud agent instance in error state:** cloud agent instances that are in error state are automatically unregistered.
- **Cleanup of orphaned, unregistered, TeamCity agents:** TeamCity agent that unregistered, and linked to a now unavailable cloud agent instance, will be proactively removed. This process should happens naturally as part of TeamCity cleanup process but it may takes a while. 

## Error handling
### Unavailability of the Docker Daemon
Availability of the Docker Daemon is assessed upon each synchronization. If no successful sync can be made with it, the cloud client will go in a error state and will prevent starting any new cloud agent instance.

As soon as the Docker daemon is available and the next sync successful, the cloud client will recover into a productive state.

### Cloud instance or cloud image related failures
If a specific failure condition is encountered for a specific cloud agent during one of its life-cycle operation (create, start, stop, ...), this instance will go into an error state.

A cloud agent in error state will effectively prevent creating any more agent of the same cloud image. This is actually mandatory for dealing with long lasting or permanent (eg. invalid container configuration) failure conditions: the cloud manager must be prevented to create an arbitrary amount of cloud agent instance (and ultimately, Docker containers) to replace the defective one.

Upon each Docker synchronization, cloud agent in error state (and their corresponding containers if any) will be removed, thus allowing new cloud agent to be started for a possible recovery.

## Thread safety
As required from the cloud API, the cloud client must use asynchronous operations to manage cloud images and cloud agent instances.

In order to enforce consistency with the client internal meta-data, but also with the Docker Daemon itself, the currently threading model has been implemented:
- Operations related to different cloud agent instances (respectively, Docker containers) can be fully parallelized.
- Operations related to a single cloud agent instance must be synchronously handled: at most one of them can be scheduled, the others will be queued (this to prevent contradictory requests to be submitted to the Daemon).
- Operations related to the general cloud client life-cycle (initialization, synchronization with Docker,...) are executed in an exclusive mode, only when no other operation is running.

With the respect to the constraints above, fairness (execution related to the order of submission of the above operations) apply.

All of the operations are expected to be executed in a relatively short time frame, with the exception of creating the Docker containers which may involves pulling  images from a Docker repository.