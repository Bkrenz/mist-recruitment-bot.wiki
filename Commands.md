# Commands

This Discord Bot utilizes Discord Slash Commands for user interaction and functionality. The general form of a Slash Command is as follows:

`/mist <subgroup> <command>`

Current supported commands are listed below.

---

## Apps Subgroup

### Command: `app`

Usage: `/mist apps app <id>`

Example: `/mist apps app 153`

This command interacts with the Mist API to request application information.
This is based on the application id, `<id`, which is the numerical code for each unique application.

Once an application has been retrieved successfully, this Bot spawns a new channel in the assigned Discord Category.
This channel is named using the form `<id>-<player name>`.
An Embed is then created with all information from the application.