# Step 1
Create a new node inheriting from the BaseDialogueNode abstract class.

1. Override `_to_dict` and `_from_dict`: These define how instances of your node are serialized/deserialized in the editor.
2. Override `process`: This is a static method which control's your node's behavior during runtime.

> [!note] 
> `BaseDialogueNode` defines a `_register_timer` method, the purpose of which may not be initially apparent.
> Say your custom node has a `LineEdit` child, which you want to connect to the EditorUndoRedoManager. If you listen for the `text_submitted` signal, the player will have to press enter in order for their changes to be registered, which could lead to data loss if they don't realize this. Using the `text_changed` signal, on the other hand, will treat each character added as its own new action. This pollutes the History tab with messages and makes actually undoing your work tedious. 
>
> Instead, pass the `text_changed` signal into the `_register_timer` method. This will delay the action being registered until after the user has stopped typing for 0.5 seconds. Or don't, I'm not your mom.

> [!important]
> Make sure your new node is a @tool script. You'll likely get a warning if you forget, but just in case.

Additionally, some nodes want access to a list of variables or characters. To connect your node to these subsystems, simply override the `subscribe_to_variables` or `subscribe_to_characters` methods to return true, respectively. 

# Step 2
Register your custom node in project settings.

Add the path to your new node to the "application/story_manager/custom_nodes" setting and reload your editor. After doing this, your new node should show up in the node editor and be processed correctly during runtime.

>[!important]
> Make sure you don't change the order the nodes are in, as much of the internal logic surrounding these nodes use its index in this internal array as a key identifier.

# Additional Notes
## Sub Nodes
This addon defines several subnodes to encapsulate behavior used across several nodes. These include:
- Condition List: Allows you to define a list of 1 or more conditional statements.
- Variable Dropdown: Handles logic relating to updating the list of valid variables.
- SignalSelector: Allows for you to define valid dialogue signal values.

