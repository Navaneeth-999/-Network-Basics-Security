# Viva Questions & Short Answers — Week 2: Network Basics & Security

**Student:** Navaneeth (`INST26CS098292`)  
**Course:** B.Tech Information Technology (2024–2028) — SRGEC, JNTUK Kakinada  
**Internship Organization:** internNova  
**Report:** `Week2_NetworkBasics_Security_Navaneeth.pdf`

---

1. **What is the difference between PAN, LAN, MAN, and WAN?**  
   They differ mainly by coverage area: **PAN** covers ~1–10 m around one person (phone + Bluetooth earbuds), **LAN** covers one room or building (home Wi-Fi or SRGEC lab), **MAN** covers a city (~5–50 km, e.g., city fiber ring connecting branches), and **WAN** covers states, countries, or the globe (the Internet).

2. **Give one real-life example where PAN, LAN, MAN, and WAN work together.**  
   Watching a lecture on Bluetooth earbuds (**PAN**) using my phone connected to home Wi-Fi (**LAN**), routed through my ISP's city fiber ring (**MAN**), and fetched from a video server in another country over the Internet (**WAN**).

3. **What is an IP address? Explain with a simple analogy.**  
   An IP address is a unique numerical label identifying a device on an IP network so data knows where to go and where to return—just like a postal house address for letters.

4. **Describe the structure of an IPv4 address using your practical example.**  
   IPv4 (RFC 791) is **32 bits** long, written as four 8-bit octets (`0–255`) separated by dots. In `192.168.55.105` with subnet mask `255.255.255.0` (`/24`), the first 24 bits (`192.168.55`) identify the network and the last 8 bits (`105`) identify my laptop.

5. **How many usable host addresses are available in a `/24` network like `192.168.55.0/24`?**  
   **254 usable hosts** (`192.168.55.1` to `192.168.55.254`). Out of 256 total addresses, `.0` is reserved as the Network ID and `.255` is reserved as the Broadcast address.

6. **What are the three RFC 1918 private IPv4 ranges?**  
   - Class A: `10.0.0.0` – `10.255.255.255` (`10.0.0.0/8`)  
   - Class B: `172.16.0.0` – `172.31.255.255` (`172.16.0.0/12`)  
   - Class C: `192.168.0.0` – `192.168.255.255` (`192.168.0.0/16`)

7. **How can your private IP (`192.168.55.105`) access websites on the public Internet?**  
   Through **NAT (Network Address Translation)** on the home router. The router swaps my private IP for its single ISP-assigned public IP when sending packets out, remembers the connection, and swaps it back when the reply returns.

8. **Why should you never share your public IP address in a public report?**  
   A public IP is globally unique and identifies your ISP/approximate city. Exposing it can make your home router a target for port scanning, unauthorized login probes, or denial-of-service (DDoS) attacks. *(In my report, only RFC 5737 documentation examples like `203.0.113.10` are used.)*

9. **What is a MAC address, and how is it structured?**  
   A **MAC (Media Access Control)** address is a 48-bit (6-byte) physical hardware identifier for a network adapter (NIC), written as six hexadecimal pairs (e.g., `00-00-5E-00-53-01` documentation format). The first 24 bits are the **OUI** (vendor ID from IEEE) and the last 24 bits identify the specific device.

10. **What is the main difference between an IP address and a MAC address?**  
    An **IP address** is logical (Layer 3), assigned by DHCP/ISP, routes packets across networks, and changes when you move to a new Wi-Fi. A **MAC address** is physical (Layer 2), burned into the NIC for local LAN frame delivery by switches (though modern OSes can randomize it per Wi-Fi for privacy).

11. **What does the `Default Gateway` (`192.168.55.1`) shown in `ipconfig` mean?**  
    It is the private IP address of my local Wi-Fi router. Whenever my laptop wants to send data to an IP outside its own subnet (`192.168.55.x`), it hands the packet to `192.168.55.1` first.

12. **Explain the difference between a modem, a router, and a switch.**  
    A **modem** converts ISP outside signals (fiber/coax/DSL) into digital Ethernet; a **router** connects separate networks using IP addresses and handles NAT/DHCP; a **switch** links wired devices inside the same LAN using MAC addresses.

13. **What is the role of an Access Point (AP) versus a Firewall?**  
    An **Access Point** plugs into a wired network and broadcasts Wi-Fi so wireless devices can join the LAN. A **Firewall** checks incoming/outgoing traffic against security rules to block unauthorized access and suspicious ports.

14. **Why does a typical home only have one plastic box instead of five separate devices?**  
    Home ISPs provide an all-in-one gateway box that combines a router, basic firewall, small 4-port switch, Wi-Fi access point, and often the fiber modem (ONT). Colleges keep them separate for higher capacity and security.

15. **What is the difference between HTTP and HTTPS?**  
    **HTTP** (Port 80) sends web traffic in readable plain text with no identity check. **HTTPS** (Port 443) encrypts HTTP inside **TLS** and verifies a digital certificate from a trusted Certificate Authority (CA) so attackers cannot read or tamper with passwords.

16. **Why is DNS called the "phonebook of the Internet"?**  
    Humans remember names like `www.example.com`, while routers need numeric IP addresses. **DNS** (Port 53) translates domain names into IP addresses—just like looking up a contact name in your phone to find the mobile number.

17. **Compare TCP and UDP in one sentence, and give one example of each.**  
    **TCP** is connection-oriented, reliable, and ordered (e.g., loading a webpage or downloading a PDF), while **UDP** is connectionless, faster, and low-delay without retransmission (e.g., live video calls, online gaming, or standard DNS queries).

18. **What happens during a TCP 3-way handshake?**  
    Before sending data, the client sends **SYN**, the server responds **SYN-ACK**, and the client replies **ACK**. This confirms both sides are ready and establishes a reliable connection.

19. **Briefly trace what happens when you type `www.example.com` and press Enter.**  
    **User** types URL → **Browser** checks cache → **DNS** resolves domain to IP → **Router** performs NAT and sends packet via modem → **Internet** routes hop-by-hop → **Server** completes TCP/TLS handshake and processes `GET /` → **Response** returns as packets and the browser renders the page.

20. **Name the top 3 home Wi-Fi security actions and the common mistake for each.**  
    1. **Change default router admin password** *(mistake: changing only the Wi-Fi password and leaving `admin/admin`)*.  
    2. **Use WPA2-AES or WPA3 encryption** *(mistake: leaving WEP or WPA-TKIP enabled)*.  
    3. **Keep router firmware updated** *(mistake: unplugging power mid-update or downloading files from unofficial blogs)*.
