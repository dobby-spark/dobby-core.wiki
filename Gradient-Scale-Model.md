## What is Gradient Scale Model?
A conversation exchange with Dobby can have multiple different states. These conversation states are defined with following tuple:  
conversation state = (`topic`, `intent`, `state`)

Following are different entity types defined for a conversation state:
* `topic` : defines the conversation topic
* `intent` : defines user's current intent (direction/sub-topic) in the conversation
* `state` : defines the current state of conversation for the intent being talked about on a topic

Conversation state changes based on user's feedback, which we call as `input`. So, the bot engine defines following function:  
`input` x (`topic n`, `intent n`, `state n`) => (`topic n+1`, `intent n+1`, `state n+1`)

With above structure, we can have conversations on any topic to an arbitrary depth, where depth is the number of exchanges on a topic, only limited by the conversation training provided to the bot.

### Simple State Transition Model
Now, when a conversation is starting from scratch, there is no conversation state defined, and one simple approach would be for the bot to probe the user for specific inputs, to establish current state, in following manner:

1. define the conversation topic
1. define user's intent for the topic
1. establish first state for the conversation

As can be seen in following example, bot starts a conversation with undefined state, then makes a conversation exchange to probe user for inputs to establish the conversation state:

| user input | matched input keyword | bot output | conversation state |
|------------|-----------------------|------------|------------|
| hello | _hello_ | what topic you are interested in? | (null, null, askTopic) |
| can you help me with **pager**? | _pager_ | ok, how can I help you with pager? | (pager, null, askIntent) |
| how should i **handle** it? | _handle_ | do you know the source of the pager? | (pager, handling, askSource) |

### Gradient Scale Transition Model
In above example, it took 3 exchanges for bot to establish the 1st full conversation state. This seems reasonable, however what if the very first input from user was "hello, how should i handle a pager?".

With above mentioned simple state transition model, bot will only be able to establish topic of the conversation from keyword _**pager**_ and will ask user "ok, how can I help you with pager?". This is unnatural conversation, user already specified what they need help with, but with simple state transition model we cannot establish full conversation state immediately.

Therefore, we introduce a new transition model, which we call "Gradient Scale" transition model. In this model we  extract following 3 categories of keyword from the user input:
* `topic`
* `intent`
* `input`

Following example illustrated how with "Gradient Scale" model we can establish conversation states that follow a more natural flow, and make state transitions using complex user inputs easily:

| user input | matched keywords | bot output | conversation state |
|------------|------------------|------------|------------|
|hello, how should i **handle** a **pager**? | (_pager_, _handle_, _hello_) | do you know the source of the pager? | (pager, handling, askSource) |

## Training for Gradient Scale Model
The key to work with gradient scale model mentioned above is the to train the bot to handle gradient scale inputs. What that means is that bot should still be able to handle the partial states if user's input did not have complete information.

### Gradient Scale Transition Function
Lets take the state transition function mentioned above, and extend it to define gradient scale transition function:  
(`i/p topic`, `i/p intent`, `i/p input`) x (`topic n`, `intent n`, `state n`) => (`topic n+1`, `intent n+1`, `state n+1`, _output msg_)

Now lets put following constraints to above transition function:
* a topic cannot be changed, once established -- in other words, if `topic n` is not null, then `topic n+1` will be same as `topic n` and `i/p topic` will be discarded
* if `intent n` is not null, then `i/p intent` must match `intent n` for this transition to be applicable
* if `input n` is not null, then `i/p input ` must match `input n` for this transition to be applicable
* if `topic n+1` is not defined, then its assumed to be same as `topic n`
* if `intent n+1` is not defined, then its assumed to be same as `intent n`
* if `state n+1` is not defined, then its assumed to be same as `state n`

With above transition rules implemented as part of our bot engine, we are ready to train our bot for handling conversations for different topics in depth.

### Gradient Scale Training Conversation
Now that we have established transition rules, we can start training our bot as following:
* if `input` is hello then `say` how can i help you?
* if `topic` is pager then transition to `state` askIntent and `say` what help you need with pager?
* if `topic` is pager and `state` is askIntent then transition to `state` askIntent and `say` have you acknowledged the pager?
* if `topic` is pager and `intent` is handling then transition to state askAck and `say` sorry, I did not understand, can you be little more specific on want help you want?

This should result in following state transition logic:

|INPUT: (`topic`,`intent`,`input`)|STATE N: (`topic`,`intent`,`state`)|STATE N+1: (`topic`,`intent`,`state`, _output msg_)|
|-----|-----|----|
|(null, null, Hello)|(null, null, null)|(null, null, null, "how can i help you?")|
|(pager, null, null)|(null, null, null)|(pager, null, askIntent, "what help you need with pager?")|
|(null, null, null)|(pager, null, askIntent)|(pager, null, askIntent, "sorry, I did not understand, can you be little more specific on want help you want?")|
|(pager, handling, null)|(pager, null, null)|(pager, handling, askAck, "have you acknowledged the pager?")|

Above training is sufficient to handle following conversation exchanges (shown with real conversation):
```
You 8:54 PM
hello dobby

Mr. Dobby Spark(@gmail.com) 8:54 PM
how can I help you?

You 8:54 PM
i need help with pager

Mr. Dobby Spark(@gmail.com) 8:54 PM
what help you need with pager?

You 8:54 PM
i dont know

Mr. Dobby Spark(@gmail.com) 8:54 PM
sorry, I did not understand, can you be little more specific on want help you want?

You 8:55 PM
i don't know how to handle it

Mr. Dobby Spark(@gmail.com) 8:55 PM
have you acknowledged the pager?

You 8:55 PM
#dobby #reset

Mr. Dobby Spark(@gmail.com) 8:55 PM
*poof*

You 8:55 PM
how do i handle a pager?

Mr. Dobby Spark(@gmail.com) 8:55 PM
have you acknowledged the pager?
```
As can be seen above, dobby is able to handle conversation with both types of user input, simple step by step, or in a single complex input statement.

.
.
.

## Old/Obsolete/Relocate
* transition input
 * `input` : defines the keywords that we are interested in from user's input
* transition output
 * `next_intent`
 * `next_state`
 * `output message`

Following relationship model is used for the conversation state machine:
* `topic` : defines the conversation topic
 * `intent` : defines user's current intent (direction/sub-topic) in the conversation
   * `state` : defines the current state of conversation for the intent being talked about on a topic
     * `input` : defines the keywords that we are interested in from user's input
       * `next_intent` : defines transition to next/new intent, when specified (no defined if no change to intent)
        * `next_state` : defines transition to next state for a given intent (not defined, if end of conversation)
        * `out_msg` : the message to send ack to user (if applicable)