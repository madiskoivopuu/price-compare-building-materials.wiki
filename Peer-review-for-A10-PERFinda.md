## Code review
### Backend

- **Controllers:** In the BE src/routes folder there are creaters, deleters, getters, setters. Those namings are uncommon, they sound like OOP methods and it took a while to realise that they are in fact controllers. 
Creaters include PUT methods - we'd rather say that POST method is a creator - you use POST to create a resource once, but PUT can be also used to replace an existing resource. 
Setter classes include POST methods - here we'd say setter is more like PATCH, that you do not create a new resource but set some value of an existing one's. 
We suggest those namings should be revised. Maybe a more common structure would be to have controller class for each domain like artistsController and have the content of creaters, deleters, getters and setters moved inside that one class.


- **Business logic and db interaction:** The logic part is in backend-main/src/database/helpers mixed with database manipulation logic, those classes are really big, handle lots of different responsibilities for different domains => **violation of single responisbility principle**, again we'd strongly suggest to follow some more widespread and known pattern, for example split codebase by domains, use layers e.g separate layer for database manipulation and business logic. The most common way here would be to use **controller-service-repository** pattern for each domain. 

- **Error handling:** Currently a lot of thrown errors have content like "Not found!". Such errors are not that useful for debugging, we suggest to always also include more details like what is not found. If the not found is thrown in block which looks for artist in db then it could for example be "Artist with id x is not found"

- **Raw SQL scripts inside code - possible SQL injection vulnerability?:**
As an example, look at this code snippet from `backend-main/src/database/helpers/creaters.ts` \
![image](https://github.com/user-attachments/assets/cd2ceba7-b584-400c-bbcf-0a107db4185f) \
A parameterized query should be used since currently, you can add any character to the input AND have it treated as part of the SQL query, when it's actually not. So a user might be potentially able to modify db content or access it in an unexpected way. Remember that this application bills the users and might have senstive content in db so this kind of vulnerability poses quite a big threat, we suggest to make sure that SQL injections are not possible.

- **Unit tests:** Backend has only two unit test classes and both are placeholder dummies, they assert 
`expect("0").toBe("0");` 
so no unit tests for BE actually, but the further you proceed with developing your application the more crucial unit tests become - you might easily break something in existing code base or accidentally lose some functionality and do not notice it before releasing. We strongly suggest to constantly cover new code with unit tests, also existing code needs unit tests.

- Otherwise the code looks quite readable and easy to understand.

### Frontend
- **Generally** The frontend code seems to be partitioned nicely into routes & components, it handles the URLs used based on dev mode and production mode, makes it easy to test locally. Commonly used functions are separated into their own file, where those can be reused.
- **Unit tests** frontend has 4 unit tests classes, 3 of them functional they seem to be ok, but are they enough to cover all FE features?

## Installation test
- Getting FE and BE running was relatively simple - the readme was sufficient. Maybe it could be made even more clear by removing steps that came with readme default template while creating the projects - for example they include steps for creating the project which is not relevant because the project is created - we need just commands to run the project.
- Nowhere was mentioned db setup - discovered from backend logs that it tries to connect to db on port 5432 and gets ECONNREFUSED because it simply does not exist. We had to dig into code to find out which database with which configurtion is needed, installed postgres, created new database, created .env file, set username, host, password, name etc. there. Probably the best way would be to dockerize the db so that on new machine you don't have to separately install and configure postgres. Alternatively if you want to avoid docker, having instructions for setting up db in readme would be helpful.

## Acceptance test

The wiki **did not include use case acceptance tests nor information on what features should be available** in the provided version of the application. Also the team did not answer to our question sent by email asking which requirements should be available in provided version.

Therefore we based our acceptance tests on use cases and their scenarios.

Testing the application required sample data in db, as there was no sample information or instructions provided we added sample data according to what seemed to be sensible to us.

If UC functionality was fully available, fulfilled criteria for main success and other scenarios in current version we marked test result as "Passed", if it was available but had some problems "Failed" if the UC functionality seemed to be not implemented yet then "N/A".

Acceptance tests of use cases

| **UC ID** | **Use Case Name**                                                                                                                                                | **Test Result** | **Comments** |
|-----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------|--------------|
| UC1       | As an artist, I want to see information about the site, so that I know the site is legitimate.                                                                 | Passed          |              |
| UC2       | As an event organizer, I want to book artists.                                                                                                                  | Failed |If clicked on artist on front page didn't find a way to book         |
| UC3       | As an artist, I want to self-promote myself on the PERFinda page.                                                                                               | N/A |Requires creating account for artist which was not implemented   |
| UC4       | As an event organizer, I want search results to display premium accounts first, followed by other results sorted alphabetically.                               | N/A |      Search does not return anything, not implemented yet         |
| UC5       | As an event organizer, I want to generate a voucher for an artist (if available) and have it sent to my email and the artist’s email.                          | N/A |   Didn't see such possibility while clicked on artists on front page    |
| UC6       | As an event organizer, I want to view similar artists on the artist profile page based on categories and genres.                                               | N/A|      If we understood correctly what is an artist's profile page than it contained only name, id and default Lorem ipsum description, not implemented |
| UC7       | As the platform owner, I want to offer different subscription packages to artists.                                                                             | Passed with notes         | Main success scenario includes making a payment that is not yet available |
| UC8       | As a user, I want to navigate to the homepage by clicking the platform’s logo in the header.                                                                   | Passed          |              |
| UC9       | As an event organizer, I want the header to stay fixed at the top of the page when I scroll, so I can easily access navigation.                                | Passed          |              |
| UC10      | As a site visitor, I want to view contact information, terms and conditions, and company details in the footer.                                                | Failed |the footer does not include contact information, nor terms and conditions, Only tekst `PERFinda© 2024 PERFinda. All right reserved.` and link to `Meist` page which also does not include that information|
| UC11      | As an event organizer, I want to search for artists by typing a keyword and being redirected to a results page.                                                | N/A| Entering something to search and pressing enter does not do anything              |
| UC12      | As an event organizer, I want to see teasers for artist profiles on the homepage based on categories, so I can quickly explore.                                | Passed | |
| UC13      | As an event organizer, I want the filters I applied on the search page to stay the same when I return to the page.                                             | N/A | No filters available/implemented yet on search page           |
| UC14      | As an event organizer, I want to view detailed artist profiles, including their contact info, services, audience size, and required space.                     | Failed | Accessed artist's profile through teaser, it only included artist's id, name and sample placeholder text |
| UC15      | As an artist, I want to view packages offered (Basic or Premium) and view the available features for each.                                                     | Passed |              |
| UC16      | As an artist, I want to manage and update my profile, sign contracts, and handle settings via an interface.                                                    | N/A | Creating an account not implemented => feature not available |
| UC17      | As the platform owner, I want to manage artist data, regions, and categories through an admin interface.                                                       | Failed | Currently the admin panel does not require login but panel with some hard-coded sample data is immediately accessible by appending /admin to url, can't manage artists data there        |
| UC18      | As an artist, I want to create one profile to represent multiple services by selecting different categories and explaining the services.                       | N/A |Creating an account not implemented => feature not available |

## Additional findings
1. The bounding box for the inputs in the login modal is barely visible.

![image](https://github.com/user-attachments/assets/416be5e4-f997-45a3-898c-363d759d64aa)

2. An image on the "Meist" tab gets overlaid on the login modal.

![image](https://github.com/user-attachments/assets/402727e5-7154-4b9c-9a58-1b653966f7bc)

3. Website design breaks when using Chrome Devtools to simulate browsing the website on a phone.

![image](https://github.com/user-attachments/assets/12621578-dac6-40b0-bd99-de30eb48a5f2)

4. Database table "users" is tried to be accessed on startup before schema is created

![image](https://github.com/user-attachments/assets/b68f6662-eacd-4797-80d0-04c05b88e063)

