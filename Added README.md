# Task 5 - Capture and Analyze Network Traffic Using Wireshark

## Objective
To capture live network packets using Wireshark and find out what kind of protocols are used in our normal internet traffic.

## Tools Used
- Wireshark (free)

## Steps I Followed
1. I installed Wireshark on my laptop.  
2. Opened Wireshark and started capture on my Wi-Fi network.  
3. Then I opened some websites like Google and YouTube to make some traffic.  
4. After around one minute, I stopped the capture.  
5. I used filters like `http`, `dns`, and `tcp` to see different types of packets.  
6. I noted down the IPs, ports, and packet details.  
7. Saved the capture file as `capture.pcap`.

## What I Found
- **HTTP packets** were used when I opened websites.  
- **DNS packets** were used to find the website names to IP addresses.  
- **TCP packets** were used for data transfer between my system and servers.  

## My Learning
I understood how data moves in networks and how Wireshark helps to see everything clearly.  
It was fun to watch live packets and learn how different protocols work together.

## Files Added  
- `README.md` → this short report
