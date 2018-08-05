These are the designed services of the Will Clinic application. Since this application uses Dependency injection, data layers have been created to ensure that if a service was to be switched out or altered that base rules have been set in place to keep the same functionality. 

This page is formatted with the following to show what the interface is and what is implementing it. In some cases there maybe duplicates as a model could potentially implement multiple interfaces.

* Service (Interface)
  * Implementation of Service (Model)


***
### Email Sender 

This service is responsible for emails for user verification, notifications and administration purposes. It contains the follow method signature(s):
```c#
Task<bool> SendEmailAsync(string recipientAddress 
```



