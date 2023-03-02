# **FINISHED BUT IN DEVELOPMENT** 

# Tutorial

Recomend creating a non sudo user to use it's folder as the main working folder

## Folders

### Creating a user

> Recomend using a username like "media"

**In an sudo user run:**

(create the user)  
```bash
sudo useradd <username>
```

(set a password for the user) 
```bash 
sudo passwd <username>
```

> Note: The rest of the tutorial should be done in the created user

***

### Creating Folders

In the new user folder that we created, we need to create some folders

#### Data Folders:  
Final Locations:

```
/home/<username>/Media
/home/<username>/Media/movies
/home/<username>/Media/series
/home/<username>/Media/downloads  
```
Creation:

> Recomended to run In the new user folder and logged in with the new user
```bash
mkdir Media  
mkdir Media/movies
mkdir Media/series
mkdir Media/downloads
```

#### Config Folders:  
Final Locations:
```
/home/<username>/apps
/home/<username>/apps/sonarr 
/home/<username>/apps/radarr 
/home/<username>/apps/jackett
/home/<username>/apps/transmission 
```
Chose one of this to:
 - Plex
```  
/home/<username>/apps/Plex
/home/<username>/apps/overseerr
```
 - jellyfin  
```
/home/<username>/apps/jellyfin  
/home/<username>/apps/jellyseerr
```

Creation:

> Recomended to run In the new user folder and logged in with the new user

```bash
mkdir apps
mkdir apps/sonarr 
mkdir apps/radarr
mkdir apps/jackett
mkdir apps/transmission
```

Chose one of this to:
 - Plex  
```bash
mkdir apps/Plex
mkdir apps/overseerr
```
 - jellyfin
```bash  
mkdir apps/jellyfin
mkdir apps/jellyseerr
```

### For the Folders the work is done :)

***

> The rest of the work should be done in a sudo user

## Install Docker and Portainer

### Install [Docker](https://www.docker.com/)
Tutorial:  
https://docs.docker.com/engine/install/

(Add the sudo user for creation to the Docker Group)  
```bash
sudo usermod -aG docker $USER
```

### Install [Portainer](https://www.portainer.io/)
```bash
docker run -d \
  --name portainer \
  -p 8000:8000 \
  -p 9443:9443 \
  --restart=always \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:latest
```

### Install containers

> Get some variables ready

For the creation of the containers we will need some variables:
 - Timezone: (find ur Timezone in the "TZ database name" row in https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List)
 - PUID: (find ur by running $ id -u `<username>`)(The `<username>` should be the user that we created)
 - PGID: (find ur by running $ id -g `<username>`)(The `<username>` should be the user that we created)

If using Plex, when U get to the Plex container creation get the `<PlexClaim>` (find ur by going to https://plex.tv/claim) 
> (Keep in mind that the claim tokens expire within 4 minutes.)
If using jellyfin, get the `<ServerIP>` (find ur by running $ ip address)

### Create the media management containers

> !!!! DON'T FORGET TO CHANGE THE VALUES WITH `<Value>` TO THE RESPECTIVE VALUE !!!!

## Create the sonarr container
```bash
docker run -d \
  --name=sonarr \
  -e PUID=<PUID> \
  -e PGID=<PGID> \
  -e TZ=<Timezone> \
  -p 8989:8989 \
  -v /home/<username>/apps/sonarr:/config \
  -v /home/<username>/Media/series:/tv \
  -v /home/<username>/Media/downloads:/downloads \
  --restart unless-stopped \
  lscr.io/linuxserver/sonarr:latest
```
## Create the radarr container
```bash
docker run -d \
  --name=radarr \
  -e PUID=<PUID> \
  -e PGID=<PGID> \
  -e TZ=<Timezone> \
  -p 7878:7878 \
  -v /home/<username>/apps/radarr:/config \
  -v /home/<username>/Media/movies:/movies \
  -v /home/<username>/Media/downloads:/downloads \
  --restart unless-stopped \
  lscr.io/linuxserver/radarr:latest
```
## Create the jackett container
```bash
docker run -d \
  --name=jackett \
  -e PUID=<PUID> \
  -e PGID=<PGID> \
  -e TZ=<Timezone> \
  -e AUTO_UPDATE=true \
  -p 9117:9117 \
  -v /home/<username>/apps/jackett:/config \
  --restart unless-stopped \
  lscr.io/linuxserver/jackett:latest
```
## Create the Transmission container
```bash
docker run -d \
  --name=transmission \
  -e PUID=<PUID> \
  -e PGID=<PGID> \
  -e TZ=<Timezone> \
  -p 9091:9091 \
  -p 51413:51413 \
  -p 51413:51413/udp \
  -v /home/<username>/apps/transmission:/config \
  -v /home/<username>/Media/downloads:/downloads \
  --restart unless-stopped \
  lscr.io/linuxserver/transmission:latest
```
## Create the media Player container

Chose one of this to:
 - Plex
   
   Create the Plex container
```bash
   docker run -d \
     --name=plex \
     --net=host \
     -e PUID=<PUID> \
     -e PGID=<PGID> \
     -e TZ=<Timezone> \
     -e VERSION=docker \
     -e PLEX_CLAIM= <PlexClaim> \
     -v /home/<username>/apps/Plex:/config \
     -v /home/<username>/Media/series:/tv \
     -v /home/<username>/Media/movies:/movies \
     --restart unless-stopped \
     lscr.io/linuxserver/plex:latest
```

   Create the overseerr container
```bash
   docker run -d \
     --name=overseerr \
     -e PUID=<PUID> \
     -e PGID=<PGID> \
     -e TZ=<Timezone> \
     -p 5055:5055 \
     -v /home/<username>/apps/overseerr:/config \
     --restart unless-stopped \
     lscr.io/linuxserver/overseerr:latest
```

 - jellyfin

   Create the jellyfin container
```bash
   docker run -d \
     --name=jellyfin \
     -e PUID=<PUID> \
     -e PGID=<PGID> \
     -e TZ=<Timezone> \
     -e JELLYFIN_PublishedServerUrl=<ServerIP> \
     -p 8096:8096 \
     -p 8920:8920 \
     -p 7359:7359/udp \
     -p 1900:1900/udp \
     -v /home/<username>/apps/jellyfin:/config \
     -v /home/<username>/Media/series:/data/tvshows \
     -v /home/<username>/Media/movies:/data/movies \
     --restart unless-stopped \
     lscr.io/linuxserver/jellyfin:latest
```

   Create the jellyseerr container
```bash
    docker run -d \
     --name jellyseerr \
     -e LOG_LEVEL=debug \
     -e TZ=<Timezone> \
     -p 5055:5055 \
     -v /home/<username>/apps/jellyseerr:/app/config \
     --restart unless-stopped \
     fallenbagel/jellyseerr:latest
```
### For the container creation it is all done :)