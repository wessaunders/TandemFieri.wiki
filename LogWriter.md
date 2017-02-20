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
//context is the activity context
LogWriter.log(context, Level.SEVERE, "Out of drive space again!!!");
```  

### How do I add a new logger? ###
Imagine that we wanted a new logger that would display all the logging messages that match a certain logging level as Toast messages.  First, create the new logger class:
```
public class ToastLogger extends Logger {
    /** 
     * Default constructor
     */
    public ToastLogger() {
        super("ToastLogger", null);

        //set the logging level of the ToastLogger to Level.INFO
        setLevel(Level.INFO);

        //create a new log handler
        //required here because we want our logger to behave differently 
        ToastLogHandler handler = new ToastLogHandler();
        handler.setLevel(getLevel());
        addHandler(handler);
    }
}
```

Notice that we added a custom handler as well, because we wanted to define how the logger would write the messages.  The handler just needs to extend the Handler class:
```
public class ToastLogHandler extends Handler {
    @Override
    public void publish(LogRecord record) {
        //use the parameter as a way to pass context
        Context context = (Context)record.getParameters()[0];

        //create the toast message
        Toast
            .makeText(context, record.getMessage(), Toast.LENGTH_SHORT)
            .show();
    }

    @Override
    public void flush() {
    }

    @Override
    public void close() throws SecurityException {
    }
}
```  
and then once this is set up, logging is exactly the same as in the previous example.  However, this time, the logging message (assuming it has the correct level) would also be displayed as a Toast.  
```
//context is the activity context
LogWriter.log(context, Level.INFO, "User was logged in successfully");
```  
  

**Do I have to make a custom log handler?**  
There are already several default log handlers in android, such as the **_ConsoleHandler_**, **_FileHandler_**, **_MemoryHandler_**, **_SocketHandler_**, and **_StreamHandler_**, so chances are good a custom log handler isn't even required.  But for scenarios that do not work with the default log handlers, adding a new handler is fairly simple.

