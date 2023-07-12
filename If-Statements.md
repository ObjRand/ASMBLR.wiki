You can use logic gates with if statements.  

You can use: ==,>=,<=,>,<,!=  
How it works: `IF "value_1", logic, "value_2", IF TRUE, IF FALSE`  

Example code using an if statement:  
`x = 0`  
`y = 0`  

`:p1`  
    `ADD x,y`  
    `PRINT `  
`END`  

`:p2`  
    `SUB y,x`  
    `PRINT `  
`END`  


`IF x,">=",y,"GOTO p1","GOTO p2"`  
`! x=3, y=2 Output: 5`  
`! x=2, y=3 Output: 1`  