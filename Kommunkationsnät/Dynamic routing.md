Den här routingtabellen pratar routrarna med varandra och uppdaterar sina tabeller automatiskt.

```
R1 ── R2 ── R3

Med statisk: du berättar för R1 hur man når R3 manuellt
Med RIP:     R2 berättar för R1 att R3 finns, automatiskt
```