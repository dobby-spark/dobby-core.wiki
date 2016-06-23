Following are the training commands for Dobby:

### Creating a conversation exchange
**Syntax:**  
`#dobby #learn #when [topic is <topic>] [[and] intent is <intent>] [[and] state is <state>] [[and] input is <input>] then [transition to [intent <intent>] [[and] state <state>] [[and] say <phrase>]`

In above command, following information is captured:
* `topic` : defines the conversation topic
* `intent` : defines user's intent (direction/sub-topic/action) in the conversation
* `state` : defines the state of conversation exchange for the intent being talked about on the topic in discussion
* `input` : defines the keywords that we are interested in from user's input

**Purpose:**  
This command is used to train Dobby for conversation exchange using Gradient Scale model. Please refer to [Gradient Scale model description](https://github.com/dobby-spark/dobby-core/wiki/Gradient-Scale-Model) to understand concepts behind it, and to use it effectively.

**Examples:**  
whenever there is message with `hi` keyword, respond back with "hello!"  
```
#dobby #learn #when input is hi then say hello!
```

### Extending vocabulary with aliases
**Syntax:**  
`#dobby #learn <alias> is #alias for <keyword>`

**Purpose:**  
Trains dobby to learn a new alias for registered keywords during conversation training.

**Examples:**  
treat hello same as hi
```
You 9:02 PM
hi dobby

Mr. Dobby Spark(@gmail.com) 9:02 PM
please configure your bot using #dobby commands

You 9:03 PM
#dobby #learn hi is #alias for hello

Mr. Dobby Spark(@gmail.com) 9:03 PM
thanks, now dobby knows hi is hello

You 9:03 PM
hi dobby

Mr. Dobby Spark(@gmail.com) 9:03 PM
hello!
```

### Conversation Reset
Syntax:  
`#dobby #reset`

**Purpose:**  
Can be used to reset/exit an active conversation with Dobby. Any subsequent user input will start new conversation and establish conversation states from scratch.

### Help Commands
Help is always available by typing `#dobby #help`. Also each additional command has more help available, e.g. `#dobby #help #learn`.

### Listing conversation training
Syntax:  
`#dobby #list #logic`

**Purpose:**  
Lists all the conversation state transition logic created based on training so far.

### Listing registered topic keywords
Syntax:  
`#dobby #list #topic`

**Purpose:**  
Lists all registered topic keywords based on training so far.

### Listing registered intent keywords
Syntax:  
`#dobby #list #intent`

**Purpose:**  
Lists all registered intent keywords based on training so far.

### Listing vocabulary (aliases)
Syntax:  
`#dobby #list #alias`

**Purpose:**  
Lists all registered aliases for different keywords registered during training.