[[Todoist]]
@labels
#projects
Use labels to track:
* context
* status
* assignee
* location
* tools

Useful labels:
@home
@work
@waiting
@in_progress
@later
@delegated
@phonecalls
@someday

[[UltraEdit]]
ALT-F5 UPPER CASE
Ctrl-F5 lower case
F5 Sentence case

[[Windows]]
wmic os get lastbootuptime
0x800719E4 ERROR_LOG_FULL
Log space is exhausted.

The transaction logs for Windows Update may be in an inconsistent state.
You can clear them by clicking the Start orb.
In the Start Search field type in cmd
Right click cmd.exe and choose 'Run as administrator'. Agree to the UAC prompt.

At the prompt, type in the below exactly as written, including the spaces, pushing Enter after each command
`
cd /d %SystemRoot%\System32\SMI\Store\Machine
attrib -s -h \*
del \*.blf
del \*.regtrans-ms
exit
`
Restart the computer now and see if it can update. 
