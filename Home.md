Welcome to the LogProxy wiki!

The main goal of this logger is that it can placed in an already existing script that uses write- commands without having to 
change features by creating Proxy functions for Write-Error, Warning, Host, Debug, and Verbose.  These proxy functions allow 
the script to log to a file as well as the screen output.  When logging to the script it will reformat the string to add 
extra useful information. In order to log to file you must create the log file then call the initialization function to setup 
the log file.  The module has the ablity to set different log levels (ERROR, WARNING, INFO, DEBUG, VERBOSE), which can be 
used to controll what information is written to the log file.  

Log Level in more details: Log levels determine which Write- commands get added to the log file and are addative in the folling 
order ERROR, WARNING, INFO, DEBUG, VERBOSE.  This means that if you select ERROR only ERRORs will show.  If you select INFO, 
ERRORs, WARNINGs, and INFOs will show.  If you select VERBOSE all files will be writen the log file.

The setup functions will "throw" errors if problems are encountered therefore it should be place in a try block. For Write-Error 
a stack trace (Get-PSCallStack) will proceed the message that was passed in.

The log will be formatted like:
    [2017-04-23T16:02:43][ ][VERBOSE][C:\Dev\GitHubProjects\LogProxy\Tests\LogProxy.Tests.ps1:Not In a Function:410][Check Name Length][Owner]
    or [2017-04-23T16:02:43][ ][VERBOSE][LogProxy.Tests.ps1:Not In a Function:410][Check Name Length][Owner]
by default, to change the format change the code in the Write-ToOutput function.