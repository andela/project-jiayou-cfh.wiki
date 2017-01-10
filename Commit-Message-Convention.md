

Always include a message with your commit. The message should be a short description of the task you've completed. We prefer short messages to long.

Include the Pivotal Tracker Story Id after the commit message in square brackets so your commit messages show up in the Pivotal Tracker story. You can use the keyword "Finishes", "Fixes", or "Delivers" to change the state of the story.

Please use "Finishes" for stories, "Fixes" for bugs, and "Delivers" to deliver a finished story for review". Including these keywords will automatically update the story on the Pivotal Tracker.

Example:

 ``` git commit -m "do the awesome [(Finishes|Fixes|Delivers) #TRACKER_STORY_ID]"```
Commit messages should be descriptive and written in imperative phrasing.

Imagine that your commit message is prefixed by "If applied this commit will"

Example

"If applied this commit will"

 ```git commit -m "add user signup functionality [Finishes #4398834]"```
