[[DHCP]] automatiserar den manuella konfigurering av IP-adress, mask, gateway och DNS på varje enhet. 

```
PC startar upp
    ↓
PC skickar DHCP Discover (broadcast)
    ↓
DHCP-server svarar med ett erbjudande
    ↓
PC får IP, mask, gateway, DNS automatiskt
```
Denna process kallas [[DORA ]]- processen
### 🔹 Vad är NAT? 
Problemet NAT löser: du har **ett publikt IP** från din ISP men **många enheter hemma** som alla behöver nå internet. 
``` 
Privata adresser               Publik adress 192.168.1.10 ─┐ 
192.168.1.11 ─┤── Router ── [203.0.113.1] ── Internet 192.168.1.12 ─┘
```
 
NAT översätter privata adresser till den publika adressen när trafik lämnar nätverket. 
### 🔹 NAT-terminologi 
Inside local: Enhetens privata IP
Inside global: Enhetens publika IP (efter NAT)
Outside local 
Outside global 

### 🔹 PAT – Port Address Translation
PAT är **NAT overload** – många enheter delar **en publik IP** via olika portnummer: