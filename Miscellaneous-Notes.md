## Possible Deprecated Files

### MatchController.cs
> This file appears to contain the same methods that reside in the MatchService class implementing the IMatchService interface. It can be found in the Controllers folder. Commenting out the entire controller appears to have no effect on the web application. Consider possibly deleting this file.

### LawyerAvailabilityController.cs
> This file appears to contain the same methods that reside in the LawyerService class implementing the ILawyerService interface. It can also be found in the Controllers folder. Commenting out the entire controller appears to have no effect on the web application. Consider possibly deleting this file.

### LawyerController.cs and VeteranController.cs
> This controllers appear to have been made obsolete by their respective Razor Pages (Lawyer and Veteran). Multiple interfaces have been also used with these Razor Pages to perform CRUD operations in a more secure fashion. Consider possibly deleting these files.  