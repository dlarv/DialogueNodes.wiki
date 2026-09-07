# The Layout
In addition to the node editor included in the base addon, this fork includes 2 other tabs: Characters and Variables. There is also a section in the project settings (applications/story_manager).

# Variables
Allows you to declare global variables. These can be accessed from any dialog tree and are appended to the bottom of any `VariableDropdown` subnode.

# Characters
Replaces the `CharacterList` used in the initial addon. In addition to defining a character's name and color, you can assign any number of expressions. These are sprites used to display different emotions/etc.

# Settings
- Custom Nodes: an array of paths to any custom nodes you have created
- Custom Text Effects: an array of paths to any custom rich text effects you have created
- Story State Path: Path to your project's StoryState resource. This saves project specific data, like global variables or characters.