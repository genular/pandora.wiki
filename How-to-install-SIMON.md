To install latest SIMON version, please make sure that you have Docker installed and running.

1. Download and install [Docker](https://docker.com). When you finished installing [Docker](https://docs.docker.com/engine/installation/) please *continue* to steps below.

2. Lets download and run the [genular/simon](https://cloud.docker.com/u/genular/repository/docker/genular/simon) image from DockerHub. 
* Then we will run `SIMON` with appropriately mounted volumes and port mapping. By default `SIMON` will run with a Docker Volume file-system inside of it.
* Please **open** your favorite **Terminal** and **run** the **command below**. If on Windows - open `Windows Power Shell` => *Click Start, type PowerShell, and then click Windows PowerShel*

```bash
docker run --rm --detach --name genular --tty --interactive --env IS_DOCKER='true' --env TZ=Europe/London --volume genular_data:/mnt/usrdata --publish 3010:3010 --publish 3011:3011 --publish 3012:3012 --publish 3013:3013 genular/simon:latest

```
3. Once command is executed and the `SIMON` is downloaded and started you can access it on `http://localhost:3010` via your web favorite browser *(we recommend [Firefox](https://www.mozilla.org/en-GB/firefox/new/))* and create your administrator account.
- If you get asked, please *allow connections* through your *Windows Firewall*.



