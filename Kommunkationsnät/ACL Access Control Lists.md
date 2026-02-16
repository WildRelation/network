En ACL är en lista med regler som filtrerar trafik på ett router-interface. Varje regel säger ja eller nej (permit or deny)

.

```
Paket anländer → ACL kollar regel 1 → matchar? → permit/deny
                              ↓ nej
                         kollar regel 2 → matchar? → permit/deny
                              ↓ nej
                         ...
                         Implicit deny ← blockerar allt som inte matchat
```
**Implicit deny** är osynlig men alltid sist i varje ACL – viktigt att komma ihåg!
[[Standard ACL]] är enkel men trubbig
 [[Extended ACL]] är mer precis och kirurgisk
[[Wildcard mask]] är en inverterad subnätmask och används i ACL-regler:

```
Subnätmask:   255.255.255.0
Wildcard:       0.0.0.255
```
### 🔹 Standard ACL – konfiguration

cisco

```cisco
R1(config)# access-list 10 deny 192.168.1.0 0.0.0.255
R1(config)# access-list 10 permit any
```

Utan `permit any` i slutet blockerar implicit deny **all** trafik!
