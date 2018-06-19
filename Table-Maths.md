## DETAILS:
Train limit=depth
Car (train cargo) limit=length

## TABLE SCHEMATIC:
 ------
|      |^
|TABLE |depth
|      |v
 ------
<length>

## TABLE GRID FORMULA:
D=depth
L=length
grid:DxL

D=(D*7)+(D-1)
L=(L*7)+(L-1)

## EXAMPLE:
grid:3x6

D=(3*7)+(3-1)
L=(6*7)+(6-1)

grid:15x31