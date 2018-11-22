# Export form
![Picture of the export form](https://github.com/mariusagur/MessageExplorer/blob/master/blob/Wiki/ExportForm.png?raw=true)

The export form lets you copy the subscriber selection in JSON format, with configurable fields and hierarchy. By default all boxes are checked. Selection change instantly updates the output.

## Hierarchy settings
# Include entities
If include entities is checked the export format will have entities as the top level of the hierarchy. If messages are included they will be listed as children of their respective messages. If messages aren't included then all subscribers from the selection will be listed as children of their respective entities.

# Include messages
If include messages is checked then messages will be included in the hierarchy. Selecting only this will make messages the top level of the hierarchy, subscribers are listed as children of their respective messages.

## Subscriber attributes
Check boxes to include the different subscriber attributes.

## Message attributes
Check boxes to include the different message attributes.

# Data export area
Multiple lines of text, indented JSON representation of the subscribers according to the current checkbox selection.