![Pollen Logo](https://github.com/bromiley/pollen/blob/master/files/pollen-logo-small.png)

# pollen configuration

Configuring pollen should be fairly straightforward, as you really only need an API key and a server address. Of course, the scripts assumes that you have permissions to do whatever it is you are trying to do!

## first run

The very first time you run pollen, the script will detect that you don't have a configuration file and will prompt you to make one. Your output will look very similar to this:

```
             _ _
 _ __ * ___ | | | ___ _ __
| '_ \ / _ \| | |/ _ \ '_ \   *
| |_) | (_) | | |  __/ | | |
| .__/ \___/|_|_|\___|_| |_| *
|_|          *

Keeping the busy analysis bees busy!

Config file not found; would you like to create it now? (y/n):
```

If you enter `y`, you'll be prompted to enter your TheHive server and API details, which will then drop you back into what's called the pollen config shell.

## navigation notes

pollen is built on multiple shells that have situational-awareness. Meaning, you cannot add a task log without first being in a case and task command prompt! However, each shell has the following options:

* `back`: Back to the previous shell
* `exit`: Exit back to the previous shell
* `clear`: Clear the screen (simply runs the Linux `clear` command)
* All inputs will accept `Ctrl+C` to drop you back to the previous menu

## config shell

Your command prompt will look like: `(pollen:config) `

This is the pollen config shell, which means you're in config mode. There are some options here that are not available elsewhere, such as reconfiguring your API details and/or displays stats about TheHive. From this shell, you have the following options:

### `reconfigure`

The `reconfigure` option will allow you to re-enter your server and API details for TheHive. You should only be using this command if you need to change TheHive instances, user accounts, or the server details have changed. I wouldn't imagine you're rotating through these frequently.

### `stats`

The `stats` command will display basic information about TheHive that you have configured for the script. Output includes your current server and API details, as well as high-level case counts. Here's an example:

```
Current TheHive Server: <redacted>
Current TheHive API Key: <redacted>
Case Stats:
	4 Open Cases
	12 Closed Cases
```

### `status`

The `status` command will display the same output as stats. I found the typos too annoying :)