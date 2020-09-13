

# Networking


## Examples
- [Multiplayer FPS Dedicated Server](https://github.com/wamiqurrehman093/network-fps-ds)


## CSharp Multiplayer
- [Master servers for network games](https://tomrijnbeek.me/blog/master-servers-for-network-games/)
- [How to Port Forward/Open Ports on a Wireless Router - Techneek TV](https://www.youtube.com/watch?v=aQXJ7sLSz14)
- [Set Up Port Forwarding on Your Xfinity Gateway](https://www.xfinity.com/support/articles/port-forwarding-xfinity-wireless-gateway)
- [Xfinity How To Port Forward - xFinity Gateway Port Forwarding Video Games Instructions Guide Help](https://www.youtube.com/watch?v=nywdnxesXY4)
- [How to Forward Ports on Your Router](https://www.lifewire.com/how-to-port-forward-4163829)


## Server Steps (win10)
 1. Visit [`whatsmyip.org`](https://www.whatsmyip.org/) and copy this address (this is your **`External Address`**)
 1. Open a **Command Prompt** (`ctrl` + `r`, `cmd`)
 2. Type `ipconfig /all` and press Enter
 3. Copy the following `Wireless LAN adapter Wi-Fi` properties:  
    **`IPv4 Address`**  
    **`Subnet Mask`**  
    **`Default Gateway`** (make sure it is the IPv4 address (`10.0.0.2`) and not the IPv6 address (`fe80::966c:3982:defa:001`))  
 4. Open the **Control Panel**
 5. Open **Network and Internet**
 6. Open **Network and Sharing Center**
 7. On the left, click **Change adapter settings**
 8. Right click on **Wi-Fi** and choose **Properties**
 9. Choose **Internet Protocol Version 4 (TCP/IPv4)** from the list
10. Click **Use the following IP address**
11. Set the **following properties** to the ones copied from the **Command Prompt**:  
    **IP address**: **`IPv4 Address`**  
    **Subnet mask**: **`Subnet Mask`**  
    **Default gateway**: **`Default Gateway`**  
12. Access your router
13. Enable **Port Forwarding**
14. Choose your computer (might need to pick `MAC` address)
15. Choose port **`5000`**
16. Launch the **Game Server**
17. **Clients** connect to your **`External Address`** on port **`5000`**
18. *...(gameplay happens)...*
19. The game ends
20. Close the **Game Server**
21. Turn off **Port Forwarding** on your router
22. Reset your adapter to **Automatically generate an IP address**


## Client Steps (any)
 1. A server instance must be running
 2. Find the **`Server External IP Address`**
 3. Launch `Client` project
 4. Enter the **`Server External IP Address`** into the `IP` field
 5. Enter the **`5000`** for the Port
 6. Press `Connect` and wait

