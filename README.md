# IoC / IP Monitor Tool

Simple C++ tool to read a list of servers and compare them against a blacklist of known malicious IPs.

## ⚙️ Features
- Reads server list from file (`IoC.txt`)
- Loads blacklist from file (`blacklist.txt`)
- Compares IPs against known malicious entries
- Generates a simple report (`report.txt`)
- Console output with basic alert highlighting



## 📁 Input format

**IoC.txt**
scanner,192.168.1.23
laptop,192.168.3.45
undefined,45.90.126.124
nas,192.132.154.123
printer,192.168.0.12
camera,192.168.1.77
router,192.168.1.1


**blacklist.txt**
10.10.0.11,ransomware
10.10.0.12,ddos



## ⚠️ Disclaimer

This project is for **educational and defensive security purposes only**.
The author is **not responsible for any misuse of this software**.  
This tool is intended to demonstrate basic IoC/blacklist checking concepts and should not be used for malicious activities.
Use responsibly and in compliance with applicable laws.


## 🚫 No Warranty

This software is provided "as is", without warranty of any kind.


## 🧠 Author
http-vincel



