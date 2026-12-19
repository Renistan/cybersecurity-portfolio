# Linux Basics (TryHackMe)

## What I learned
- Core Linux commands for navigating, viewing files, and checking a system's health.

## Identity and navigation commands
- whoami: shows which user I am currently logged in as.
- hostname: shows the name of the machine I am on.
- pwd: shows which folder (directory) I am currently in.
- ls: lists the files and folders in the current directory.
- cd: changes directory (moves into a different folder).
- echo: prints text or a value to the screen.

## Viewing files
- cat <file>: prints the entire content of a file to the screen.
- less <file>: opens a file in a scrollable viewer, useful for long files.
  - Press q to exit and return to the normal prompt.
- Pipe (|): sends the output of one command as the input to the next.
  - Example: cat call-ecto1.sh | less
  - This prints the script's content, then feeds it into less so I can scroll through it instead of it all flooding the screen at once.

## System information commands
- lsb_release -a: shows details about the Linux distribution installed (name, version, codename). The -a flag means "show all available info".
- df -h: shows disk space usage (how full the storage is), in a human-readable format (-h = human-readable, shows MB/GB instead of raw bytes).
- free -h: shows memory (RAM) usage, also in human-readable format.

## Services
- systemctl status <service>: shows whether a specific background service is running, and since when.
- systemctl status (no service name): shows the overall runtime status of the system.
- If the output drops into a scrollable view instead of returning to the prompt, press q to get back out.

## Scripts
- A bash script is a file containing a series of commands, saved together so they run as one unit.
- Scripts end in the .sh extension.
- They are often shown in green in the terminal and have the execute permission set, which allows them to be run, not just read.

