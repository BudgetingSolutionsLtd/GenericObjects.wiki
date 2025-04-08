# }func_Find and Replace

## Purpose  

Standard find and replace tool that finds a string and replaces it with an input.  

## Syntax 

`RunProcess( '}func_Find and Replace',
	'pString', <<pString>>,
	'pFind', <<pFind>>,
	'pReplace', <<pReplace>> );`  
`returnString = CellGetS( 'SYS Process Logging', '}func_Find and Replace', 'Return string' );`

## Parameters

`pString`   string to perform the find and replace on.  
`pFind`   substring that is replaced by pReplace  
`pReplace`   substring that replaces pFind  

## Example
`RunProcess( '}func_Find and Replace',
	'pString', 'Foo Fighters',
	'pFind', 'Foo',
	'pReplace', 'Bar' );`  
`returnString = CellGetS( 'SYS Process Logging', '}func_Find and Replace', 'Return string' );`  

returns `returnString = 'Bar Fighters'`  

# }func_Add Code to Cube Rule

## Purpose
blah blah blah blah

## Syntax


## How to use

# }func_Add Code to TI Process

## Purpose

## How to use

# }func_Create Multi-Level Hierarchy From Attributes

## Purpose

## How to use

# }func_Create Picklist Cube

## Purpose

## How to use

# }func_CreateHierarchyByAttribute

## Purpose

## How to use

