A conversation exchange with Dobby can have multiple different states. These conversation states are defined with following tuple:  
conversation state = (`topic`, `intent`, `state`)

Following are different entity types defined for a conversation state:
* `topic` : defines the conversation topic
* `intent` : defines user's current intent (direction/sub-topic) in the conversation
* `state` : defines the current state of conversation for the intent being talked about on a topic

Conversation state changes based on user's feedback, which we call as `input`. So, the bot engine defines following function:

`input` x (`topic n`, `intent n`, `state n`) => (`topic n+1`, `intent n+1`, `state n+1`)

### Simple State Transition Model
Now, when a conversation is starting from scratch, there is no conversation state defined, and one common approach would be for the bot to probe the user for specific inputs, to establish current state, e.g.:

| user input | matched input keyword | bot output | next state |
|------------|-----------------------|------------|------------|
| hello | (null) | what topic you are interested in? | (null, null, null) |
| can you help me with **pager**? | _pager_ | ok, how can I help you with pager? | (pager, null, null) |
| how should i **handle** it? | _handle_ | do you know the source of the pager? | (pager, handling, askSource) |

In above example, it took 3 exchanges for bot to establish the 1st full conversation state. This seems reasonable, however what if the very first input from user was "hello, how should i handle a pager?".

### Gradient Scale Transition Model
With above mentioned simple state transition model, bot will only be able to establish topic of the conversation from keyword _**pager**_ and will ask user "ok, how can I help you with pager?". This is unnatural conversation, user already specified what they need help with, but with simple state transition model we cannot handle this conversation.

Therefore, we introduce a new transition model, which we call "Gradient Scale" transition model, illustrated with following example:

| user input | matched keywords | bot output | next state |
|------------|------------------|------------|------------|
|hello, how should i **handle** a **pager**? | (_pager_, _handle_, null) | do you know the source of the pager? | (pager, handling, askSource) |

In the above example, we go beyond a single keyword extraction, and instead extract following 3 categories of keyword from the user input:
* `topic`
* `intent`
* `input`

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