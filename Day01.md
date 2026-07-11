# Cybersecurity
Cybersecurity is the process of protecting digital devices, networks, and information from cyber threats and attacks
Kali Linux is a free Linux operating system designed for cybersecurity and ethical hacking.
# 5 Phases of hacking
# Footprinting/Information Gathering
1. Collect information about the target.
2. Example:-Domain name ,Ip adresses,email etc
3. Domain:- Name of the website like google.com
4. Think of a house , where  IP address = the house address , and port number is a specific door of service inside the house.
5. Port number is a logical communication endpoint on a computer that let network services reciecve or sent data
6. Ip address(internet protocal adress) unique number assigned to a device on a network. 

# Scanning
1. Find open ports , services and vulnerabilities(security weakness that should be fixed).
2. Tools: nmap, Nessus
3. Nmap(Network Mapper):- It is network scanning tool that find device on network and discover open ports or detect operating system.
4. Nessus:- It is a vulnerability scanner.
# Gaining Access
1. Test wheather vulerabilities can be exploited(Take advantage of or using a weakness)
2. Done only with permission during ethical hacking
3. Ethical hacking:- It is authorized testing of system to find and report vulnerabilities (security weaknesses so they can be fixed).

# Maintain Access
1. check wheathe you stayed inside the system after getting access

# Covering tracks
1. Hiding or removing the evidence of your action.
2 Ethical hacker do not do this during authorized testing.

# Install and setup kali (Booted)
1. Search kali in  chrome and click on downloads and tap on installer images and download x64 or x86_64.
2. Search rufus (used to create a bootable USB drive) and download rufus-4.15.exe	Standard	Windows x64
Install kali onto the USB 

3. Go to disk management and right click on OS(c:) and click on shrink volume .Enter the amount of space to shrink in MB for device like me with 476.92 GB allow 81920
casual learning - 60 GB (61,440)
why 81,920 instead of 80000 because 1GB = 1024 mb(80x1024=8190)

4. when writing the USB complete close it don't start
5. Now open BIOS after restart and check in advance setting :-
Secure Boot Control (Disable,because it can block kali linux from booting or installing propely) 
In Boot you can priorites the which can open first 

6. Start installing and you will see error maybe during software selection then uncheck TOP 10 and Default and the continue you can intall it later (remove the usb and remember username and passward)

# .md (Markdown)
It is a simple text file used for notes and documentation.

# Sudo apt update 
Sudo maeans run commond with administrator(root)
apt means package manager use by kali

# Unboot pendrive 
1. Open cmd
2. Type disk part and enter
3. Type list disk
4. Type select disk 2
5. Type clean (after clean it will not show so need to use one more cmd)
7. Create partition primary
6. After that we need to format it 
