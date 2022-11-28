Sadly, this plugin isn't running on some kind of a server. It runs on your computer so you will need to open ports in order to host.
# Method 1: Opening ports on wifi router
Every router has other GUI so I can't put every possible combination here. However there's a website with all the routers.  
https://portforward.com/router.htm

# Method 2: tunnels
If you are unable to open ports in your router, you can use tunnels that will forward your connections to the internet.  
Ngrok is pretty good but it sadly doesn't support UDP packets. 
## ZeroTier One
ZeroTier, creates a virtual wifi network on it's servers. Every client can access each others' open ports.
In my opinion it's the best solution (and it's free).  
https://www.zerotier.com/
<details>
  <summary>Tutorial</summary>
  
  ### Creating a network
  First, go to https://my.zerotier.com/ and log in. After that click **Create network** (if you don't have one yet).  
  ![image](https://user-images.githubusercontent.com/58263600/204222415-669a0895-2316-458c-afe4-44c73cf8b6b3.png)  
  After that, you can configure it to your needs.
  ### Downloading zerotier
  All downloads for Windows and Mac can be found [here](https://www.zerotier.com/download/), but if you're using Linux you can just download ZeroTier in your terminal.  
  Arch:
  ```
  sudo pacman -S zerotier-one
  ```
  Snap
  ```
  sudo snap install zerotier
  ```  
  Debian
  ```
  curl -s https://install.zerotier.com | sudo bash
  ```  
  Or you can compile it yourself https://github.com/zerotier/ZeroTierOne
  After that, open your terminal, start and enable all the required services.
  Systemd (Arch)
  ```
  systemctl enable zerotier-one.service && systemctl start zerotier-one.service
  ```
  Service (Debian)
  ```
  service enable zerotier-one.service && service start zerotier-one.service
  ```  
  
  ### Connecting to the network
  To do so, you will need the network id, it can be found next to the network on the list.

  #### Windows
  On the bottom-right of your screen you should see an orange icon. Right click on it

  #### Linux
  ```
  sudo zerotier-cli join <network id>
  ```
  If you see `0 join connection failed` check your ID and see if the service is running.
 
  Now, you should be able to see yourself in the **Members** section.
  ![image](https://user-images.githubusercontent.com/58263600/204309322-5d1a8753-628d-4a59-88bd-b30fab62004e.png)

  

</details>


## localtonet
It's the only actual tunneling service I found that supports UDP, however it's limited to 1GB/month and has bad performance.  
https://localtonet.com

**(if you know any other good services, let me know)**