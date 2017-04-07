# HIP4

`| B | C | N | 4 |
| LC| 0 | 0 |TTL|
|     ADDR 0    |
|     ADDR 1    |`

# TCP

`=Seqnum
=Acknum
=Flags: SYN, ACK, RST, FIN
=WindowSize

|              SEQUENCE NUMBER                |
|             ACKNOWLEDGE NUMBER              |
|SYN|ACK|FIN|RST|0000|00000000| WINDOW SIZE   |
0   1   2   3   4    8        16 	 		  32`
