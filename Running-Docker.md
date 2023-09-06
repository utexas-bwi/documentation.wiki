Lab machines should have Docker installed.  If Docker does not appear to be installed, contact your system admin to install it.

## When the machine allows users in the docker group

Some machines are configured to allow users to run docker who do not have sudo permissions.  Test that you can run docker without sudo with
```
docker run hello-world
```
You should see an output similar to this
```
Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

If instead, you receive a permission denied error, either you admin needs to add your user to the docker group, or the machine is not configured to allow unprivileged users.

## Docker Rootless Mode

As an alternative you can run docker in rootless mode.  To do so, an admin will have needed to install some tools with
```
sudo apt-get install docker-ce-rootless-extras uidmap dbus-user-session
```

To run docker in rootless mode, you will need to run the following commands and add the provided PATH and DOCKER_HOST variables to your `~/.bashrc` file.
```
dockerd-rootless-setuptool.sh install
```
... add the variables to `~/.bashrc`.

Next test rootless mode with
```
docker run hello-world
```

You should see the output from above.  If you are still having issues, contact your system admin.

## Notes about using Rootless Mode

Note that when running in rootless mode, images will be stored locally, and you will not have access to the system docker images.  As such, be diligent about removing old images when you no longer need them, as some can take up quite a bit of space.  Also, backup important images to DockerHub or to your own storage media.

Also, some privileged ports will be unavailable to rootless containers and some features are unavailable.  See the Known Limitations in the Docker rootless mode documentation https://docs.docker.com/engine/security/rootless/#known-limitations .