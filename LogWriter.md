The LogWriter class provides a singleton instance that exposes logging capabilities.  It considers logging levels (the standard logging levels that are available in android) and allows for a single log entry to be written to multiple logging targets by exposing the ability to add multiple loggers, which in turn can contain handlers that handle the logging messages in different ways.

#### The logging levels that are available in android are (in descending order): ####
- SEVERE (highest value)
- WARNING
- INFO
- CONFIG
- FINE
- FINER
- FINEST (lowest value)

Only messages that match the current minimum logging level and above will actually be logged.  So, if the minimum logging level was set to **_WARNING_**, and a logging message that was assigned the **_FINE_** level was encountered, that logging message would **NOT** be logged.  However, a logging message that was assigned the **_WARNING_** or **_SEVERE_** level would be logged.

**So how do I use it?**
_Glad you asked!_

Here are some examples: 
### Setting the minimum logging level ###
The default logging level in android is INFO.  What if we only want to log SEVERE and WARNING entries?  Simple:
```
LogWriter.setMinimumLoggingLevel(Level.WARNING);
```  
and then to write a logging message:
```
LogWriter.log(_context_, Level._SEVERE_, "Out of drive space again!!!");
```  

### How do I add a new logger? ###
Imagine that we wanted a new logger that would display all the logging messages that match a certain logging level as Toast messages.  First, create the new logger class:
```
```

Notice that we added a custom handler as well, because we wanted to define how the logger would write the messages.  The handler just needs to extend the Handler class:
```
```

