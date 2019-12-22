Transistoric implements several logic gates via intersections. The gates are as below:
```
 A
01
01 01 C
01
 B
```
`A XOR B`
```
       A
      01
 D 01 01 01  B
      01
       C
```
`((A OR C) XOR (B OR D))`
***
Other gates implementable are shown below:
```
 A
01
04 01  C
01
```
`A OR C`
***
For all gates, diodes may be necessary to prevent current flowing back.