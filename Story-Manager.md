# Basics
The `StoryManager` is a singleton intended to act as the interface between the dialog system and the rest of your game. The base class defined in the addon provides a few methods to allow you to manage events and variables, but you can also extend this class to provide unique behavior.

If you choose to do this, you'll need to manually change the singleton in the globals project setting menu.

# Signals
The base class defines 2 methods which can be used when defining signals: `get_valid_signals` and `get_signal_from_key`. The base version of this addon uses `dialogue_signal(String)` to communicate with the outside world. In my personal project (where I've been testing this addon), I've been using `dialogue_signal(Enum)`, where the enum is defined in my StoryManager. The current version of this addon supports both approaches.

`get_valid_signals` is used in the editor by `SignalNode`s/etc to display a list of (in my use case) enum keys.

`get_signal_from_key` is used during runtime to convert from a string (which the SignalSelector subnode serializes its value as) into an enum.