# Data Types
There are five standard data types:
Array, Float, String, Int, Bool

If you want to convert a var from one data type to another, use the standard library: "convert"


## Array

Arrays have 4 functions for manipulating and reading them:

### APND  

(Append to list, return list back)

`Example:`  
`list = [1,2,3]`  
`APND list,4`  
`PRINT return #Output: [1,2,3,4]`  


### GET-IDX  
(Get from array with index, return what we got)

`Example:`  
`list = [1,2,3]`  
`GET-IDX list,0`  
`PRINT return #Output: 1`  


### SET-IDX  
(Set from array with index and give argument, return list back)

`Example:`  
`List = [1,2,3]`  
`SET-IDX list,0,2`  
`PRINT return #Output: [2,2,3]`  

### POP  
(Remove from array with index and shifts items in array, return list back)

`Example:`  
`list = [1,2,3]`  
`POP list,0`  
`PRINT return #Output: [2,3]`  

