# Step 1
Create a new node inheriting from the BaseDialogueNode abstract class.

1. Override `_to_dict` and `_from_dict`: These define how instances of your node are serialized/deserialized in the editor.
2. Create new `Processor` inheriting from `DialogueNodeProcessor`
3. Override your processor's `process()` method to include your node's runtime logic. This method will be called by `DialogueParser`.
4. Override your node's `get_processor_path() to return the path to your custom processor.

> [!note] 
> `BaseDialogueNode` defines a `_register_timer` method, the purpose of which may not be initially apparent.
> Say your custom node has a `LineEdit` child, which you want to connect to the EditorUndoRedoManager. If you listen for the `text_submitted` signal, the player will have to press enter in order for their changes to be registered, which could lead to data loss if they don't realize this. Using the `text_changed` signal, on the other hand, will treat each character added as its own new action. This pollutes the History tab with messages and makes actually undoing your work tedious. 
>
> Instead, pass the `text_changed` signal into the `_register_timer` method. This will delay the action being registered until after the user has stopped typing for 0.5 seconds. Or don't, I'm not your mom.

> [!important]
> Make sure your new node is a @tool script. You'll likely get a warning if you forget, but just in case.

>[!important] Reason for DialogueNodeProcessor 
>Previously, you'd include your node's process logic inside the class itself, which was convenient, as everything was in the same place.
>However, this would cause issues when trying to export your project.
>`EditorUndoRedoManager` dne when project is exported. Since the nodes reference this object, you'll want to exclude the nodes/ directory inside your export settings. But this will cause a error when exporting your project, if your process logic is stored w/in that directory too.
>As such, the process logic is defined separate from the nodes, where it can be accessed by both the editor and at runtime.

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

