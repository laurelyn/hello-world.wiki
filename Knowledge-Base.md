[[Todoist]]  

[[UltraEdit]]
ALT-F5 UPPER CASE
Ctrl-F5 lower case
F5 Sentence case

[[Windows]]
wmic os get lastbootuptime

0x800719E4 ERROR_LOG_FULL
Log space is exhausted.

The transaction logs for Windows Update may be in an inconsistent state.
Start a command window with Run As Administrator.

At the prompt, type in the below exactly as written, including the spaces, pushing Enter after each command
`
`cd /d %SystemRoot%\System32\SMI\Store\Machine`  
`attrib -s -h \*`  
`del \*.blf  `
`del \*.regtrans-ms ` 
`exit ` 

Restart the computer now and see if it can update. 
