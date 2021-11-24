## Requirements
**1. Authentication**
> Description: User can create an account with their user information (name, surname, citizen id, birth date, address, etc.).
> The user will authenticate by email and password to access the website. 

**2. Navigation**
> Description: The website must be navigated to the right pages. For example the users need to authenticate themselves first before access the website.
> So it will be redirect to `/login` every time users try to access the website without log themselves in.

**3. Retrieving Data**
> Description: This website retrieve the data from external API(Government, Service site). We need to make sure that we retrieve the data correctly so it > > will not display to the users incorrectly.

**4. Vaccination Services**
> Description: This will include making an appointment, cancellation and making a walk-in request. We need to make sure that all services are working with out any defects. 


## Test Status
Right now we only have 3 tests about navigation systems. More will be added soon
|Requirements|Description|Test case ID| status |
|------------|------------|--------|-----------|
|Navigation|Test rendering homepage | NA01| passed |
|Navigation|Test redirect for login required page | NA02 | passed |
|Navigation | Test navigation to signup page | NA03 | passed |

> Passed: 3 | Failed: 0 | Success Rate 100%

