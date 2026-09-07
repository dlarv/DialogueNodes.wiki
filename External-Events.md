# The Basics
Events allow you to temporarily pass control from your `DialogueParser` to the outside world. Examples may include initiating combat in the middle of a dialog tree or playing a cutscene.

# Custom Dialogue Nodes and Events
Normally, a `DialogueNode` advances the dialog by recursively calling `DialogueParser.proceed(...)`. To instead initiate an event, have your custom node call `DialogueParser.start_event(...)` instead. 

It should be noted that all this will do is prepare the parser for the event, you'll have to pair this with a signal or similar communication. 

`Signal` and `SetSignal` nodes have a toggle which can be used to either proceed normally or start an event. A script outside of the addon can listen to the `dialogue_signal` signal on the `DialogueBox` or `StoryManager` and begin the event.

Alternatively, the `start_event` method mentioned earlier has an optional param of type Variant which is bubbled up to the StoryManager. So one could override `StoryManager.start_event(...)` for external communication if desired.

Once the external script wants to pass control back to the dialog box, it should call `StoryManager.end_event`.

# Communicating Back to the Dialogue World
To get information obtained during an event back to the `DialogueParser` you'll need to set a global variable using the interface provided by `StoryManager`.  

The `DialogueParser` creates its own copy of `variables` upon start and updates the list of global variables inside `StoryManager` upon completion. Due to this slight desync, its not entirely clear whether the value held by the parser or StoryManager is correct after an event. To remedy this, the parser is assumed to be correct unless explicitly told otherwise. To do so, when altering a variable during an event, use `StoryManager.set_event_variable` instead of `StoryManager.set_variable`. When the event ends, any variables set this way will be injected into the parser.

>[!note]
> At the moment, passing a non-declared global variable name will fail, however technically it could be possible to modify a local variable this way. I may implement this behavior once I have a proper testing environment set up.