# Knowledge base

## Brief view

https://stackoverflow.com/questions/17720587/c-sharp-cancel-windows-shutdown

### shutdown /a

> shutdown /a only cancels the timeout period prior to shutdown (e.g., if you've started a system shutdown with shutdown /t 30). Once the shutdown process itself has started, it cannot be stopped. – 
Chris J
> Jul 18, 2013 at 10:33

### Silent shutdown cancellations

>    Silent shutdown cancellations will no longer be allowed
>
>    In Windows XP, applications are allowed to veto WM_QUERYENDSESSION without displaying any UI indicating why they need to cancel shutdown. These "silent shutdown failures" are highly frustrating to users, who often take a minute or two to realize that shutdown has failed because no UI was displayed.
>
>    Windows Vista will eliminate this possibility by displaying UI even if an application vetoes WM_QUERYENDSESSION.
>
>    Applications should not block shutdown
>
>    If you take only one thing away from reading this topic, it should be this one. You will be presenting the best experience to your users if your application does not block shutdown. When users initiate shutdown, in the vast majority of cases, they have a strong desire to see shutdown succeed; they may be in a hurry to leave the office for the weekend, for example. Applications should respect this desire by not blocking shutdown if at all possible.

## Block kill process is not allowed
https://stackoverflow.com/questions/6974822/shutdown-hook-c

## Run process during shutdown is not allowed
https://stackoverflow.com/questions/6753215/run-process-during-windows-shutdown

## WM_QUERYENDSESSION
https://stackoverflow.com/questions/2273106/why-do-other-applications-still-shutdown-even-when-i-return-false-to-the-wm-quer  
https://learn.microsoft.com/en-us/windows/win32/shutdown/wm-queryendsession?redirectedfrom=MSDN

## Message window without interface
https://stackoverflow.com/questions/47767786/how-to-prevent-a-system-shutdown-without-having-a-window?noredirect=1&lq=1

## ShutdownBlockReasonCreate
https://stackoverflow.com/questions/7538006/prevent-windows-shutdown-with-custom-message  
https://stackoverflow.com/questions/29190413/can-anyone-provide-an-example-of-how-to-use-windows-shutdownblockreasoncreate

## Record Windows shutdown cancel behavior

A test shows Windows will send and wait program to process `WM_QUERYENDSESSION`.  
If program response immediately but returns FALSE,  
Windows will keep to wait up to 60 seconds.  
After that, Windows will cancel shutdown, return to lock screen.  
During the wait, all process are hanged, like pausing a virtual machine.