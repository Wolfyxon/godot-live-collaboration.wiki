Sadly, this plugin isn't running on some kind of a server. It runs on your computer so you will need to open ports in order to host.
# Method 1: Opening ports on wifi router
Every router has other GUI so I can't put every possible combination here. However there's a website with all the routers.  
https://portforward.com/router.htm

# Method 2: tunnels
If you are unable to open ports in your router, you can use tunnels that will forward your connections to the internet.  
Ngrok is pretty good but it sadly doesn't support UDP packets. 
## ZeroTier One
ZeroTier, creates a virtual wifi network on it's servers. It's not a tunneling service, you can't open your ports to the entire internet, but you can open them to people in your remote virtual network. Every client can access each others' open ports without having to be in the same wifi network.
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
  ystemctl start zerotier-one.service
  ```
  Service (Debian)
  ```
  service start zerotier-one.service
  ```  
  ⚠️ **If you want to use `enable` so the service will start with your PC, make sure to always leave the network or you will connect to it every time leaving your machine vulnerable.**
  
  ### Connecting to the network
  To do so, you will need the network id, it can be found next to the network on the list.

  #### Windows
  On the bottom-right of your screen, click the arrow to open an menu. You should see an orange icon. Right click on it.  
![image](https://user-images.githubusercontent.com/58263600/204311451-fb68eb0c-4178-4e5b-85c8-b5760882b527.png)  
Then press join network.  
![image](https://user-images.githubusercontent.com/58263600/204311540-f97b7ce1-4ebc-49a0-97a2-6a982a3f9991.png)  
A window will pop-up, you have to type the network ID here and press **join**.  
![image](https://user-images.githubusercontent.com/58263600/204311929-3d663c92-8e6d-4f95-b5f6-bbacd98bf476.png)  
You are now connected!  
![image](https://user-images.githubusercontent.com/58263600/204312192-b590e130-36ee-4660-846a-043539026f75.png)


  #### Linux
  ```
  sudo zerotier-cli join <network id>
  ```
  If you see `0 join connection failed` check your ID and see if the service is running.  
  To leave network, type:
  ```
  sudo zerotier-cli leave <network id>
  ```  
  You can see your currently connected networks by running  
  ```
  sudo zerotier-cli info
  ```


  **Now, you should be able to see yourself in the **Members** section.**
  ![image](https://user-images.githubusercontent.com/58263600/204309322-5d1a8753-628d-4a59-88bd-b30fab62004e.png)
### Summary
Now, other users in the network will be able to ping and connect to your open ports using your local IP address which can be found in the **Members** section. For more information, go to the ZeroTier website or [create an issue](https://github.com/Wolfyxon/godot-live-collaboration/issues).
  

</details>


## localtonet
It's the only actual tunneling service I found that supports UDP, however it's limited to 1GB/month and has bad performance.  
https://localtonet.com

**(if you know any other good services, let me know)**