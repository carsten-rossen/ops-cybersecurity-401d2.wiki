https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/

Hackers need to understand how to clear or modify logs so that they do not get caught.
* Imagine that hacking is like stealing a cookie from a cookie jar that's surrounded by fresh snow. Tampering with logs is like covering your tracks on the way out.

There are 4 steps to covering your tracks:
1. disable auditing
2. clearing logs
3. modifying logs
4. erasing command history

Disable auditing
* first step for hackers
* Auditpol: a popular command line tool
  * disables logging
  * shows the level of logging that is set on a computer
* hackers like to only modify the logs that would have captured their activity

Clearing logs
* top methods for Windows:
  * clearlogs.exe
  * meterpreter
  * Windows Event Viewer
* top methods for Linux:
  * shred

Modifying logs
* this is as easy as modifying a text file
* you just need to know where the logs are
  * if the logs are difficult to find, the hacker may spend time looking for them, which in turn creates more logs and makes it harder for them to cover their tracks

Deleting commands
* bash commands are found in ~/.bash_history