Following are the training commands for Dobby:

## Logic building

### Creating new logic statement
Syntax:  
`#dobby #logic #when [ topic is <topic> and] [intent is <intent>] [and state is <state>] [and input is <input>] then [transition to [intent][/<state>] and] [say <phrase>]`

Examples:
* whenever there is message with `hi` keyword, respond back with "hello!"  
`#dobby #logic #when input is hi then say hello!`
* 