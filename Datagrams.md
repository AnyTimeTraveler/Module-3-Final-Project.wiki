# Beacon

```
| B | C | N | 4 |
| LC| 0 | 0 |TTL|
|     ADDR 0    |
|     ADDR 1    |
```
# HIP4
```
|    H   |    I   |    P   |    4   |
|              SrcAddr              |
|              DstAddr              |
|     SrcPort     |     DstPort     |
|LinkCost| NULL   |  NULL  |   TTL  |
```

# TCP

```
|          T         |   C    |   P   |  4    |
|              SEQUENCE NUMBER                |
|             ACKNOWLEDGE NUMBER              |
|SYN|ACK|FIN|RST|0000|00000000| WINDOW SIZE   |
0                    1        2               4
```