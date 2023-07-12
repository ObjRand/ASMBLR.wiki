## How does returning work here?
Well, when you run a function that is supposed to return something, it stores the return value to a variable called "return"  

Example:  
`ADD 1,2 !return = 3`  
`ADD return,1 !return = return + 1`  
`PRINT return !Output: 4`  

If you want to use return as an argument in a function BEFORE you even ran a command, you must set return to the type of the argument (This is a hurdle and WILL be fixed in the next versions):  
`ADD return,1 !Output: ERROR`  

`return = 0`  
`ADD return,1 !Output: 1`  