# Chat formatting cheat sheet


The chat system supports the use of markdown, a cheat sheet for which can be found here:

https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet


##Implemented
**Tagging another user in a chat**
An '@' symbol before a username tags the user in the conversation.  The tagged user will recieve a notification informing them they have been tagged.

_@Dave is in this conversation_


**Adding a tag to a conversation**
A '%' symbol before the type of tag adds that tag to the conversation.  The tag has to be one of the predefined options - users cannot add their own.

_this is a %bug_

It is important to note that the formatting must be clean, i.e. it must be '%feature ' with a space at the end, there cannot be a full stop or other formatting.


**Adding a cost to a conversation**
A '$' symbol before a number adds that number as the conversations cost

_This conversation has a cost of $10_

A known bug is the need to refresh the page before the cost will update



**Changing the priority of the conversation**
a '^' symbol before either 'Low' 'Normal' or 'High' will change the priority of the conversation

_this conversation is ^High priority_

The same bug exists in this as in cost, whereby page must be refreshed
