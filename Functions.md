# }func_Find and Replace

**Purpose**  

Standard find and replace tool that finds a string and replaces it with an input.  
  
  
**Syntax** 

`RunProcess( '}func_Find and Replace',`  
`    'pString', pString,`  
`    'pFind', pFind,`  
`    'pReplace', pReplace);`  
`returnString = CellGetS( 'SYS Process Logging', '}func_Find and Replace', 'Return string' );`

**Parameters**  

`pString`   string to perform the find and replace on.  
`pFind`   substring that is replaced by pReplace  
`pReplace`   substring that replaces pFind  

**Example**  

`RunProcess( '}func_Find and Replace',`  
`	'pString', 'Foo Fighters',`  
`	'pFind', 'Foo',`  
`	'pReplace', 'Bar' );`  
`returnString = CellGetS( 'SYS Process Logging', '}func_Find and Replace', 'Return string' );`  

returns `returnString = 'Bar Fighters'`  

# }func_Add Code to Cube Rule

**Purpose**
Adds code to the start or end of a cube rule.  

Single quotes in the rule code must be replaced with `' | char(39) | '` 

**Syntax**  

`RunProcess( '}func_Add Code to Cube Rule',`  
`    'pCubeName', pCubeName,`  
`    'pSourceInstance', pSourceInstance,`  
`    'pSourceDB', pSourceDB,`  
`    'pStartEnd', pStartEnd,`  
`    'pLine1', pLine1,`  
`    'pLine2', pLine2,`  
`    'pLine3', pLine3,`  
`    'pLine4', pLine4,`  
`    'pLine5', pLine5,`  
`    'pLine6', pLine6,`  
`    'pLine7', pLine7,`  
`    'pLine8', pLine8,`  
`    'pLine9', pLine9,`  
`    'pLine10', pLine10,`  
`    'pLine11', pLine11,`  
`    'pLine12', pLine12,`  
`    'pLine13', pLine13,`  
`    'pLine14', pLine14);`  

**Parameters**  

`pCubeName`    
`pSourceInstance`    
`pSourceDB`    
`pStartEnd`    
`pLine1`    
`pLine2`    
`pLine3`    
`...`  

**Example**  

`RunProcess( '}func_Add Code to Cube Rule',  `  
`'pCubeName', 'Sales',  `  
`'pSourceInstance', 'Dev',  `  
`'pSourceDB', 'Development',  `  
`'pStartEnd', 'Start',  `  
`'pLine1', 'SKIPCHECK;',  `  
`'pLine2', '',  `  
`'pLine3', '# Sales Calculation',  `   
`'pLine4', '[' | char(39) | 'Revenue' | char(39) | '] = N: [' | char(39) | 'Price' | char(39) | '] * [' | char(39) | 'Quantity' | char(39) | '];');`    
 

This will add  
` SKIPCHECK; `  
` `  
` # Sales Calculation; `  
` ['Revenue'] = N: ['Price'] * ['Quantity']; `   
  
to the start of the Sales cube in the Development database within the Dev instance.

# }func_Add Code to TI Process

**Purpose**  

**Syntax**  

**Parameters**  

**Example**  

# }func_Create Multi-Level Hierarchy From Attributes

**Purpose**  

**Syntax**  

**Parameters**  

**Example**  

# }func_Create Picklist Cube

**Purpose**  

**Syntax**  

**Parameters**  

**Example**  
# }func_CreateHierarchyByAttribute

**Purpose**  

**Syntax**  

**Parameters**  

**Example**  

