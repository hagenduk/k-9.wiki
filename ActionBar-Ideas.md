## ToDo
* hide subject in MessageView when it's not ellipsized in the actionbar
* new message on the right top corner not refresh
* get the reply/forward/... options back in the messagelist, in what way?
     * if selection is 1 message have them in the context actionbar

## Ideas
### MessageView
* Moving all actions to the actionbar. The order being ( ranked always -> if room ):
  next, previous, delete, {reply, reply all, forward, share}, archive, star, move, copy, select text, show full header
    * **obra:** remove 'show full header'
* Get rid of move/copy/add star since starring icon is on the top and the other ones make more sense in the MessageList

## Questions
### FolderList
* Do we want a bottom bar? What's on it?

### Accounts
* Do we want a bottom bar? What's on it?

## Bugs
* "Inbox" item in dropdown doesn't work when e.g. in Drafts folder

### MessageList
* Swipe to select a message shows "1 selected".  Tapping on that message to unselect still shows "1 selected".