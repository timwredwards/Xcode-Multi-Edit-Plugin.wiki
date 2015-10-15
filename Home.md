Welcome to the Xcode-Multi-Edit-Plugin wiki!

In a nutshell:

The plugin is loaded, menu bar items are added, and when activated, creates a MultiEditContext instance. This finds the range of the selected text, adds a a text field at the location of the selected range over the top of the source code text view, and also creates a new view at the location of the next occurrence of the selected string.

When the text field is edited, the text at the location of the string occurrences are edited and the views extended/shortened. When enter is pressed everything is saved.