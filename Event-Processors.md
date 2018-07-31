# Event Processors

Event processors are the main thing that this game will be running on. Event Processors will be plugins that can be attached to the Game Mode object. The game mode will be responsible for receiving events and passing them to the appropriate event processor. 

### Event Processor Types
There will be many events to process, thus many event processors. This is where the list of event processors should be kept up to date:

| Event Processor Name | Link | Brief Description |
| ------ | ------ | ------ |
| EPRC_Dialogue | (link) | This processor will receive any dialogue events that are to be run and parse through them. This includes interacting with the UI to show text and the characters that are speaking. |
| EPRC_Decision | (link) | This processor will receive any decision event that needs to be made by the player during the game. This should only include allowing the player to select a decision and then passing them straight off to another event. |
| EPRC_Combat | (link) | This processor will receive any combat events that the player will be placed in. This should include the name of the area the battle will take place in and a list of enemies that will be fought. |