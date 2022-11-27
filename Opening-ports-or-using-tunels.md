Sadly, this plugin isn't running on some kind of a server. It runs on your computer so you will need to open ports in order to host.
# Method 1: Opening ports on wifi router
Every router has other GUI so I can't put every possible combination here. However there's a website with all the routers.  
https://portforward.com/router.htm

# Method 2: Connecting to ngrok
If you are unable to open ports on your wifi router, there's a command line tool that can forward your packets into the web. https://ngrok.com/  

## Installing
Here's an installation guide for Linux, Mac and Windows: https://ngrok.com/download  
It's also available for Arch Linux on the AUR: https://aur.archlinux.org/ngrok.git

## Starting the tunel
Godot used UDP packets for it's multiplayer API so you will need to run:
```
ngrok udp <server port>
```
Default port is `2137` so:
```
ngrok udp 2137
```