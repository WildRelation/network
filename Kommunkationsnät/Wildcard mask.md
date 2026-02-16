**0 = måste matcha, 1 = bryr sig inte:**

```
192.168.1.0  0.0.0.255  → matchar hela 192.168.1.0/24
192.168.1.10 0.0.0.0    → matchar exakt 192.168.1.10
0.0.0.0      255.255.255.255 → matchar alla adresser (= any)
```

**Applicera på interface:**

cisco

````cisco
R1(config)# interface g0/1
R1(config-if)# ip access-group 10 out
```

---

### 🔹 Extended ACL – konfiguration

Syntax:
```
access-list [nr] [permit/deny] [protokoll] [källa] [destination] [port]
````



**Exempel – blockera HTTP från ett specifikt nät:**

cisco

```cisco
R1(config)# access-list 110 deny tcp 192.168.1.0 0.0.0.255 any eq 80
R1(config)# access-list 110 deny tcp 192.168.1.0 0.0.0.255 any eq 443
R1(config)# access-list 110 permit ip any any
```
