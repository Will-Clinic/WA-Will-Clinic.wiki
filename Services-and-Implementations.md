These are the designed services of the Will Clinic application. Since this application uses Dependency injection, data layers have been created to ensure that if a service was to be switched out or altered that base rules have been set in place to keep the same functionality. 

This page is formatted with the following to show what the interface is and what is implementing it. In some cases there maybe duplicates as a model could potentially implement multiple interfaces.

* Service (Interface)
  * Implementation of Service (Model)

Table Of Contents
> * [IEmailSender](#iemailsender)
>   * EmailSender
> * [ILawyerService](#ilawyerservice)
>   * LaywerService 
> * [ILawyerVerificationService](#ilawyerverificationservice)
>   * LaywerVerificationService 
> * [ILibraryService](#ilibraryservice)
>   * LibraryService 
> * [IMatchService](#imatchservice)
>   * MatchService
<br/>

***
### IEmailSender 

This service is responsible for emails for user verification, notifications and administration purposes. It contains the following method signature(s):
```c#
Task<bool> SendEmailAsync(string recipientAddress, string subject, string htmlContent, string plainText);
```
The EmailSender model implements this interface and uses it with the SendGrid API to send emails dependent on what their contents are. Depending on where this is being instantiated will determine if the email content is for user validation, notifications or administration purposes.

<br/>

***
### ILawyerService

This service provides access to queries and CRUD operations on Lawyer entities. It also provides abstractions to many-to-many relationships that use junction tables to reduce the overall complexity of these operations. It contains the following method signature(s):
```c#
Task<Lawyer> GetLawyerByPrincipalAsync(ClaimsPrincipal principal);
Task<Lawyer> FindAsync(string id);
Task<bool> TryUpdateAsync(Lawyer lawyer);
Task<bool> LockOutAsync(string id);
Task<IEnumerable<LawyerSchedule>> GetSchedulesAsync(string lawyerId);
Task<bool> AddScheduleAsync(LawyerSchedule lawyerSchedule);
Task<bool> UpdateScheduleAsync(LawyerSchedule lawyerSchedule);
Task<bool> DeleteScheduleAsync(LawyerSchedule lawyerSchedule);
Task<bool> AddLibraryToLawyerAsync(string lawyerId, long libraryId);
Task<bool> RemoveLibraryFromLawyerAsync(string lawyerId, long libraryId);
Task<bool> MergeLibraryListWithLawyerAsync(string lawyerId, IEnumerable<long> libraryIds);
Task<bool> MatchWithVeteranAsync(string lawyerId, string veteranId);
Task<bool> VerifyBarStatus(string id);
```

These are implemented within the LawyerService model. This where a majority of the interactions regarding lawyer information will be handled through the application. Refer below for more information regarding the methods.

<br/>

### FindAsync(string id)

>This method is used to find a specific lawyer within the database via an id. This id is created through registration process and is stored via Identity which is why in this instance the variable is of type string.

<br/>

### GetLawyerByPrincipleAsync(ClaimsPrinciple principle)

> This method is used to find a Lawyer by a given Claims principle. Inside the method we check to see if Identity has a 
> lawyer with a given principle. A null is returned if the user given to us by Identity is null otherwise we continue by
> including the schedules and libraries associated with that user id.

<br/>

### GetSchedulesAsync(string lawyerId)

> This method is how we retrieve schedules based off of a given lawyerId. We use the lawyerId as our parameter to create a
> list of schedules from the LawyerSchedules table. 

<br/>

### AddScheduleAsync(LawyerSchedule lawyerSchedule)

> This method is used to add a schedule to a specific lawyer. It takes in a paramater of type LawyerSchedule. It first checks if the incoming parameter is null and if it is, it will log the information and return a false. If it passes this check, it will add the changes to the database. There is a try-catch to save the changes to the database in which if it is successful, it will return a true, otherwise it will log the error and return false

<br/>

### UpdateScheduleAsync(LawyerSchedule lawyerSchedule)

> Method that will update the incoming schedule in the database. It takes in a parameter of type LawyerSchedule. The method first checks if the incoming parameter is null or if the requested schedule doesn't exist within the database, it will log an error and return a false. After this check, the method proceeds to update the database with the incoming schedule information. Then in a try-catch block, it will try to save the changes and if it is successful it will return a true or catch and log the error and return a false

<br/>

### DeleteScheduleAsync(LawyerSchedule lawyerSchedule)

> This method is used to removed the specific schedule in the database. It takes in a parameter of type LawyerSchedule. It will first check if the incoming parameter is null or if the requested schedule doesn't exist within the databse, it will log an error and return a false. After this check, it will remove the schedule from the database. Then in a try-catch block, it will attempt to save the changes and on success will return a true or catch and log the error then return false.

<br/>

### AddLibraryToLawyerAsync(string lawyerId, long libraryId)

> Method that adds a specific library to a specific lawyer. It takes in the parameters of type string lawyerId and string libraryId. It first will check if the connection already exists and will return false if it does. After this check, the method proceeds to create a LawyerLibraryJunction with the lawyerId and the libraryId and storing that within the LawyerLibraryJunction table. Then in a try-catch block it tries to save the changes to the database and returns true on success or catches the error and logs it, returning a false.

<br/>

### RemoveLibraryFromLawyerAsync(string lawyerId, long libraryId)

> This method is used to remove a specific library from the associated lawyer id. It takes in the parameters of type string lawyerId and string libraryId. First, the method takes these two parameters to create a LawyerLibraryJunction object named junction. After, junction is checked to see if it is null at which point it will log the error and return false. After this check, it will then remove the requested junction from the database. In a try-catch block, it will try to save the changes and return a true or catch the error and log it, returning a false.

<br/> 

### MergeLibraryListWithLawyerAsync(string lawyerId, IEnumerable< long > libraryIds)

> This method is used to perform CRUD operations on the many-to-many relationships between a specific lawyer and specific library. This takes in the parameters of type string lawyerId and IEnumerable< long > libraryIds. Based off of the incoming libraryIds and lawyerId, a call is made to the database to get the existing relationships stored in currentLibraryIds. After, the libraryIds are then iterated through except those that exist within the currentLibraryIds and a new LawyerLibraryJunction is added per libraryId. 

> After this call, The method iterates through the currentLibraryIds except those matching the libraryIds and is removing old relationships between the Lawyer and associated Libraries. Following that there is a try-catch block that attempts to save the changes to the database and will return true on success or it will catch the error and log it, returning a false. 

### LockOutAsync(string id)

> Currently Not implemented

<br/>

### TryUpdateAsync(Lawyer lawyer)

> Currently Not implemented

<br/>

### VerifyBarStatus(string id)

> Currently Not implemented

<br/>

***
### ILawyerVerificationService
Note: Bar Code can be called Bar ID, Bar number, or Licence Number as well.They all refer to the same thing.

This service is responsible for injecting the dependency for the web scrapper to verify the Lawyer's bar code, email, and 
if they are validated to perform lawyer duties. It scrapes the [WSBA](https://www.mywsba.org/PersonifyEbusiness/Default.aspx?TabID=1538&Usr_ID=000000009999). It contains one method to be implemented.
```C#
string BuildUrl(int num);
async Task<BarInfo> FetchBarInfoAsync(string url);
public async Task<bool> IsValidLawyerAsync(int barNumber, string email)
```


### Task<bool> IsValidLawyerAsync(int number, string email);
> This method takes in the Lawyer's bar code as number and their email as string. Within this method it calls on two helper methods defined in the class, LawyerVerificationService, which implemented the ILaywerVerificationService interface. After webscraping in the helper functions, the method will return true if and only if email matches the inputted email, if their occupation on WSBA is set to lawyer, and if they are considered to be eligible to practice law on WSBA.

### string BuildUrl(int num)
> This method creates the correct URL to web scrape depending on the Layer's inputted bar code. Bar codes can range from being 4 to 6 digits, however, the URL needs a 12 digit bar code. The current code will insert (prepend) as many 0 as it needs to make the bar code 12 digits long. Returns the URL as a string.

### async Task<BarInfo> FetchBarInfoAsync(string url)
> This is the actual web scraping. It instantiates a new ScrapingBrowser (Downloaded from NuGet) and navigates to the given url. It looks at the CSS of the given page and instantiates a new BarInfo object to store the information it received from scraping the CSS. The method returns the said BarInfo obj.

***
### ILibraryService
> This service provides access to queries on the Library entities via dependency injection. All methods are GET where they will return a single or IEnumerable type of Library.
```C#
public IEnumerable<Library> GetAllLibraries();
public async Task<IEnumerable<Library>> GetAllLibrariesWithLawyers();
public async Task<IEnumerable<Library>> GetAllLibrariesForVeteranAsync(string veteranId);
public async Task<IEnumerable<Library>> GetAllLibrariesWithLawyers();
public async Task<Library> FindLibraryByIdAsync(long id);
public Task<IEnumerable<Library>> FindLibrariesByNameAsync(string name);
```

### GetAllLibraries()
> Returns all libraries as a IEnumerable<Library> within the Library Entity.

### GetAllLibariesWithLawyers()
> Returns all libraries where at least one Lawyer has associated themselves with as a IEnumerable<Library>. This is accomplished by getting a distinct List of Library IDs that is in the LawyerLibraryJunction and joining it to Libraries on ids.

### GetAllLibrariesForVeteranAsync(string veteranId)
> Returns IEnumerable<Library> for all libraries that a Veteran has chosen. It intakes the veteran ID to check the VeteranLibraryJunction.

### GetAllLibrariesForLawyerAsync(string veteranId)
> Returns IEnumerable<Library> for all libraries that a Lawyer has chosen. It intakes the lawyerID to check the LawyerLibraryJunction.

### FindLibraryByIdAsync(long id)
> Returns a single Library that was found by the given ID of a library.

### FindLibrariesByNameAsync(string name)
> Currently yet implemented

***
### IMatchService
> This service matches a lawyer with a veteran. It uses dependency injection to look for established matches and display them on the lawyer and veteran Razor Pages.
```C#
        bool IsInQueue();
        bool IsMatched();
        bool HasCompletedForm();
        bool IsVerified();
        VeteranQueue GetQueueItem();
        Task<VeteranLawyerMatch> GetMatchAsync();
        List<LawyerAvailability> GetLawyerAvailability(string lawyerId);
        Task<List<VeteranLawyerMatch>> GetMatchesAsync();
        void AddtoQueue(string userId);
        void FindVeteran();
        void AcceptTimeSlot(int timeId);
        VeteranIntakeForm GetForm(int matchId);
```
#### IsInQueue()
> This method determines whether a veteran is in the queue to be matched with a lawyer. It grabs the logged in veteran's user info and searches VeteranQueue table to see if the veteran is in it. If found, the method returns true. Otherwise, it returns false.

#### IsMatched()
> This method determines whether a logged in lawyer or veteran is matched. It detects whether the user is a lawyer or veteran and then searches for their ID in the VeteranLawyerMatches table. A match returns true, and no match returns false.

#### AddToQueue()
> This method adds a veteran to the VeteranQueue table if they have not already been placed in the queue or matched. There is no return value. It is unknown whether this method is actually be used because it contains a obsolete VeteranQueue class.

#### FindVeteran()
> This method finds a veteran from the VeteranQueue table. It then creates a VeteranLawyerMatch object and adds it to the database. The veteran is then removed from the VeteranQueue table. Like AddToQueue(), this method is using an obsolete VeteranQueue class, so it's possible it isn't being used.

#### GetMatchesAsync()
> This method returns a list of veterans who are matched with a currently logged in lawyer. The veteran information is grabbed from the VeteranLawyerMatch table and added to a list which is then returned. The intake form of each veteran is also added to each match for the lawyer to view.

#### GetMatchAsync()
> This method returns a lawyer that has matched with the veteran who is currently logged in. Lawyer information is retrieved from the VeteranLawyerMatch table.

#### GetLawyerAvailability()
> This method returns a list of a lawyer's available days and times for a veteran to view. It is unknown whether this method is actually being used because it involves the LawyerAvailability class, which is considered obsolete.

#### AcceptTimeSlot()
> This method allows a veteran to accept a given time slot for a lawyer. Once the time slot is approved, it is removed from the LawyerAvailability table. Because this method is also using the obsolete LawyerAvailability class, it might not be used.

#### HasCompletedForm()
> This method determines whether a veteran has completed a form. It searches for the VeteranIntakeForms table for any forms that belong to the currently logged in veteran. If the method finds a match, it returns true. Otherwise, false is returned.

#### GetQueueItem()
> This method returns a VeteranQueue object associated with the currently logged in veteran. It is unknown whether this is method is being used because it utilizes the obsolete VeteranQueue class.

#### GetForm()
> This method grabs a VeteranIntakeForm object based on the matchId entered into the method. It first finds a veteran ID associated with the matchId. A userId is also queried, but it does not appear to be used (consider deleting). The intake form is then searched for with the veteran ID and then returned.

#### IsVerified()
> This method determines whether a lawyer has been verified. It first grabs the currently logged in lawyer's ID and then checks the lawyer's IsVerified property. If that property is true, the method returns true. Otherwise, the method returns false.
