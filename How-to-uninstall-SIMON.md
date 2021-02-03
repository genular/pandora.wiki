Please make sure that you have a backup of all you data before proceeding.

To uninstall SIMON please open your Terminal and execute following Docker commands:

```
## 1. Stop currently running docker container
docker stop genular
## 2. Delete docker SIMON data storage
docker volume rm genular_data
## 3. Prune docker system and remove all containers, images, volumes with one command.
docker system prune -a
```
