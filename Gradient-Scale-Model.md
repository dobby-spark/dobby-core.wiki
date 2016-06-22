Following are different entity types defined for a conversation state:
* state defining entities:
 * `topic` : defines the conversation topic
 * `intent` : defines user's current intent (direction/sub-topic) in the conversation
 * `state` : defines the current state of conversation for the intent being talked about on a topic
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