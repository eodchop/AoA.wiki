When you want add a message to the local chat only you should use the ChatHandler object like so;
`ChatHandler.pushMessageLocal("Your Message");`

If you want to add a message to your current chat room, publicly for everyone to see and store in firebase, do;
`ChatHandler.pushMessagePublic("Your Message");`

_Note: These messages support both plain text and HTML. Local messages are not saved server side!_
