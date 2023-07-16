There are five standard data types:
Array, Float, String, Int, Bool

If you want to convert a var from one data type to another, use the standard library: "convert"


## Converting Data
Use TS to convert any data type to a string. (EX. TS 1 -> "1")  
Use TI to convert some data types (STR, FLOAT) to a integer. (EX. TI "1" -> 1)  
Use TF to convert some data types (STR, INT) to a integer. (EX. TI "1.0" -> 1.0)  

## Array

Arrays have 4 functions for manipulating and reading them:

### APND  

(Append to list, return list back)

`Example:`  
`list = [1,2,3]`  
`APND list,4`  
`PRINT return !Output: [1,2,3,4]`  


### GET-IDX  
(Get from array with index, return what we got)

`Example:`  
`list = [1,2,3]`  
`GET-IDX list,0`  
`PRINT return !Output: 1`  


### SET-IDX  
(Set from array with index and give argument, return list back)

`Example:`  
`List = [1,2,3]`  
`SET-IDX list,0,2`  
`PRINT return !Output: [2,2,3]`  

### POP  
(Remove from array with index and shifts items in array, return list back)

`Example:`  
`list = [1,2,3]`  
`POP list,0`  
`PRINT return !Output: [2,3]`  

## Arithemetic Types (Int & Float)

### ADD (EX: ADD 1,2 OUTPUT: 3)
### SUB (EX: SUB 1,2 OUTPUT: -1)
### MUL (EX: MUL 2,2 OUTPUT: 4)
### DIV (EX: DIV 4,2 OUTPUT: 2.0)
### FDIV (EX: FDIV 4,2 OUTPUT: 2)
### POW (EX: POW 4,2 OUTPUT: 16)
### MOD (EX: MOD 5,2 OUTPUT: 1)

## String
You can print strings.  
Example: `PRINT "Hello World!","\n"`  

You can assign strings.
Example: `test_var = "Hello World!"`

## Bool
You can print bools.  
Example: `PRINT true,"\n"`  

You can assign bools.
Example: `test_var = false`

