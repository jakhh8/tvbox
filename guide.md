## Step 1
unplug 5tb
boot archiso

verify the internal drive is name /dev/sda (lsblk -f)
potentially update userconfig

git clone https://github.com/jakhh8/tvbox ~/setup

run the archinstaller with this user_config (archinstall --config ~/setup/user_configuration.json)

setup user/passwd

cp ~/setup /mnt/home/<username>/setup

unplug usb

reboot


## Step 2
log in (potentially through ssh)
plug in 5tb drive in usb3.0

run ~/setup/setup-tvbox.sh


## Step 3
run this command to check gluetun setup
```
docker exec gluetun wget -qO- https://ipinfo.io
```

open http://tvbox:8080
find password ```docker logs qbittorrent | grep password```
set permanent password

lock qbittorrent to vpn
settings -> advanced -> network interface = tun0
save

go to ipleak.net torrent address detection click activate
paste magnet link into qbittorrent
check on website if this is protonvpn ip

wire up *arr
prowlarr: http://tvbox:9696
sonarr: http://tvbox:8989
radarr: http://tvbox:7878
romarr: http://tvbox:6868
complete first-run auth setup in each

add qbittorrent as download client in sonarr radarr romarr
settings -> download clients -> + -> qbittorrent
host: gluetun
port: 8080
api key: qbittorrent api key
for romarr host: localhost

click test then save

set root folders
settings -> media management -> add root folder -> /tv  /movies  /roms


sync indexers via prowlarr (http://gluetun:9696)
indexers -> + -> flaresolverr (tag flaresolverr)
indexers -> add indexer:
    1337x (tagged), tpb, tgalaxy, limet
settings -> apps -> + add sonarr radarr romarr (using localhost:PORT for romarr and APP_NAME:PORT for sonarr and radarr) with their api keys found in settings -> general


romarr direct download (tvbox:6868)
settings -> indexers -> +
    built-in http/direct: Myrient
Enable
    interactive search, automatic search
set priority 1
settings -> download clients -> +
    Direct/HTTP
priority 1
settings -> platforms/media management
    make sure folders match es-de
    enable auto extract


add network drive
windows explorer -> this pc -> map network drive -> \\tvbox\Media -> connect using different creds -> login with username + samba password


configure kodi and moonlight on tv
kodi -> media -> library -> videos -> add videos -> browse -> root filesystem -> /mnt/media/movies
same for tv, but set content type to tv show
settings -> general -> add-ons -> unknown sources
settings -> general -> add-ons -> update from unknown sources

enable hw accel
settings -> player -> videos -> allow hardware accelleration -> vaapi

kodi - addons:
tmdb helper
add-ons -> install from repo -> kodi add-on repo -> video add-ons -> TheMovieDB Helper
kodiarr
settings -> add-ons -> install from zip -> ~/repository.addonniss.zip
settings -> add-ons -> install from repo -> repository.addonniss -> program -> kodiarr
add-ons -> my add-ons -> context menus -> kodiarr instant -> configure
radarr url: http://localhost:7878, folder /movies
sonarr url: http://localhost:8989, folder /tv
skiptro
add-ons -> install from repo -> kodi add-on repo -> services -> skiptro


select moonlight from flex launcher
enter 4 digit pin for pc