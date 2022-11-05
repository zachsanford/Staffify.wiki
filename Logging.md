### 🔍 Overview

Logging was added in the v0.1.1 release of Staffify. This was built with Serilog. Logging is featured on all of the web pages as well as the Database API Service.

### 📝 Configuration

| File |
| --- |
| [~\Serilog\Program.cs](https://github.com/zachsanford/WRM-Software-Assessment/blob/main/Staffify/Program.cs) |

I configured the logging service to write to a file. When the web application is ran for the first time, it will create a `\Log` directory and populate a new log daily.

```c#
Log.Logger = new LoggerConfiguration()
    .WriteTo.File("Log/.log", rollingInterval: RollingInterval.Day)
    .CreateLogger();
```
