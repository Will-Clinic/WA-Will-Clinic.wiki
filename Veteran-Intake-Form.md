# Veteran Intake Form Implementation
This page provides detail creating the veteran intake form process. 


## Implementations

This documentation covers major process to create the veteran intake form. Some of the important methods and files will be addressed to help understand the implementation.

### VeteranIntakeFormController.cs

#### Overall Process
When veteran enters the form dashboard page `Index/Veteran`, user will have options to create a new application, continue filling out the form, or view completed form. Only certain links will be displayed based on the progress with the form.

1. Creating a Form
Process of completing the form is divided into 8 different Views. Each Views display different list of questions that veterans are required to answer. At the end of process (step 8), that is where the validation will occur checks if all of the required questions have been answered. If not, user will not be able to complete the process.

2. Continue Filling out the Form
When a veteran 'Save and Exit's while creating a form, the form will be saved as the state of where it was left off. Veteran will be able to go straight back to where he/she left off with the process. If veteran desires to start fresh, forms can be deleted. 

3. View Completed Form
Once form is completed, veteran has options to edit, view, delete the form. **These methods are not fully implemented at this time.**

#### GoToStep
This method acts as a router. During the 8 step process, each methods are calling this methods to redirect one page to another.

```c#
        [HttpGet]
        public IActionResult GoToStep(byte step = 0)
        {
            if (step == 1) return RedirectToAction(nameof(CreateStep1));
            if (step == 2) return RedirectToAction(nameof(CreateStep2));
            if (step == 3) return RedirectToAction(nameof(CreateStep3));
            if (step == 4) return RedirectToAction(nameof(CreateStep4));
            if (step == 5) return RedirectToAction(nameof(CreateStep5));
            if (step == 6) return RedirectToAction(nameof(CreateStep6));
            if (step == 7) return RedirectToAction(nameof(CreateStep7));
            if (step == 8) return RedirectToAction(nameof(CreateStep8));
            return RedirectToAction(nameof(CreateStep0));
        }
```

#### CreateStep 1 ~ 8
Each CreateStep have its own ViewModel. New IntakeFormViewModels gets pushed out to View pages to obtain answers for each questions. Each required questions/properties within the ViewModels are not annotated as 'required' at this time, so that users are free to 'Save & Exit' at any stage of this process without filling out the required questions.
- Throughout both Get and Post methods, `CurrentStep` is being reassigned to keep track of last page user is on in case user quits out of page. 

```c#
        [HttpGet]
        public async Task<IActionResult> CreateStep1()
        {
            IntakeFormViewModel1 ifvm = new IntakeFormViewModel1();
            VeteranIntakeForm veteranIntakeForm = _context.VeteranIntakeForms.FirstOrDefault(form =>
                    form.VeteranApplicationUserId == _userManager.GetUserId(User) &&
                    form.IsCompleted == null
                );
            if (veteranIntakeForm != null)
            {
                ifvm.FullLegalName = veteranIntakeForm.FullLegalName;
                ifvm.Address = veteranIntakeForm.Address;
                ifvm.PhoneNumber = veteranIntakeForm.PhoneNumber;

                veteranIntakeForm.CurrentStep = 1;
                _context.Update(veteranIntakeForm);
                await _context.SaveChangesAsync();

                return View(ifvm);
            }

            return View(ifvm);
        }

                return RedirectToAction(nameof(GoToStep), new { step = currentForm.CurrentStep });


        [HttpPost]
        [ValidateAntiForgeryToken]
        public async Task<IActionResult> CreateStep1([Bind("FullLegalName,Address,PhoneNumber,Exit")] IntakeFormViewModel1 intakeFormViewModel)
        {
            VeteranIntakeForm currentForm = _context.VeteranIntakeForms.FirstOrDefault(form =>
                form.VeteranApplicationUserId == _userManager.GetUserId(User) &&
                form.IsCompleted == null
            );

            currentForm.TimeStamp = DateTime.Now;

            currentForm.FullLegalName = intakeFormViewModel.FullLegalName;
            currentForm.Address = intakeFormViewModel.Address;
            currentForm.PhoneNumber = intakeFormViewModel.PhoneNumber;

            if (intakeFormViewModel.Exit != null)
            {
                _context.VeteranIntakeForms.Update(currentForm);
                await _context.SaveChangesAsync();
                return RedirectToAction("Index", "Veteran");
            }
            currentForm.CurrentStep = 2;
            _context.VeteranIntakeForms.Update(currentForm);
            await _context.SaveChangesAsync();

            return RedirectToAction(nameof(GoToStep), new { step = currentForm.CurrentStep });
        }
```
Once `Post` method gets called, all of users answers inside the ViewModel gets gets assigned to an `VeteranIntakeForm` class and saves onto the database. This is the object that will hold all of the form answers and eventually will be used to create the official Documentation.
At the end of Post, it gets redirect to GoToStep method with the parameter of next step integer.

### IntakeFormViewModel.cs

