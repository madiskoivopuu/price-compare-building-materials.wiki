# Project roles

Aleksander Kattel: Front-end developer, UI and UX designer
- Iteration 1: functional requirements, use cases
- Iteration 2: front-end developer, UI and UX
- Iteration 3: front-end developer, UI and UX
- Iteration 4: front-end developer, UI and UX

Jaan Nigul: Front-end engineer
- Iteration 1: project plan
- Iteration 2: frontend engineer
- Iteration 3: full-stack engineer, release manager
- Iteration 4: full-stack engineer, system administrator

Madis Kõivopuu: QA engineer, Backend engineer
- Iteration 1: project vision, project plan
- Iteration 2: back-end engineer, QA: K-rauta scraper, documenting, communication with customer
- Iteration 3: back-end engineer, QA, communication with customer
- Iteration 4: back-end engineer, communication with customer

Mattias Kimst: Backend engineer
- Iteration 1: non-functional requirements, team meeting host
- Iteration 2: back-end engineer, categories and search endpoints, Bauhof scraper
- Iteration 3: back-end engineer, customer communication
- Iteration 4: back-end engineer, customer communication

# Communication
Team members have made a group on Messenger, where we will talk about project details. We are fairly active on Messenger, so text sent there will be noticed quite fast. Also we meet each week on Wednesday evening face to face in Delta for more effective discussions.

We have also set up a Messenger group with customer for faster communication on the go. In addition, we can use email to share information, documents etc. with the customer. We have agreed to make video calls as needed if we need to discuss details of the project or share progress and ask feedback.
Main person that contacts the customer is Madis. Every week, the customer receives a status update of what functionalities we have implemented and what our plans are for the next week. In case of questions that need answer from the customer rise about the issue which is assigned to a specific team member, the team member will send a message in the Messenger group chat with the customer.

# Work process
### How and using what materials the customer is going to understand what you are going to build:
 For discussing about potential looks for the user interface of the application, we intend to create wireframes in Figma to show potential designs and ask for feedback. To express an idea quicker, it's possible to use a drawing program during a meeting to show the idea and ask for a quick scratch paper prototype from customer.\
Back-end details are discussed in a more broad manner with the customer. We will talk about the components used for the back-end and why it is used, but mostly focus on how the logic/backend behaves without going to much into technical details.\
A simple way we plan to use in order to express how the front- and back-end are going to communicate is to use a high level system design diagram. That way, the client can see how the entire system is supposed to work. For specific actions, use case diagrams will be used.

### How do you determine that the customer is accepting your solution proposal

Initially we give a list of functional and non functional requirements and ask feedback for them. If we get feedback we modify requirements accordingly. If no more feedback is given, we ask for **clear approval** for the set of requirements. Only if requirements are clearly approved we use them. In case we find out that we need to define any new requirement or modify existing we again ask for feedback and clear approval. For website design we send Figma designs and ask for feedback and finally clear approval. If a working prototype of some version of the application is ready, we give it for customer to test and ask for feedback. We implement all the feedback and let customer retest until they have no additional feedback and clearly approve the solution. Only in that case we proceed with implementing new functionalities. This is registered in wiki [customer feedback section.](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Customer-feedback)

### How you are internally going to build the accepted solution (who assigns the tasks, who is going to implement it, will the tests be written, will code be reviewed, who is going to verify, who is doing the validation, etc.)

For every iteration, we have a discussion in our Messenger group chat about who takes which tasks. Every person takes tasks related to their role, currently there are only two different task types: frontend and backend. The member who is assigned to a task creates a branch for the task and implements it (it is allowed to use one branch for multiple tasks). The same person must cover the added code with unit and integration tests. Then if that member pushes the code to repository, the set of existing unit, integration and e2e-tests and code quality analyzing tools like lint, checkstyle, jacoco etc are run in pipeline. If all checks are successful, they make a pull request and two other team members will do a code review. If any pipeline check fails or code reviewer requests changes, the code must be fixed by the assignee. If both reviewers approve the changes, the code is tested manually by Madis the QA. Any issues found by reviewers or QA must be fixed and then reviewed and tested again until reviewer and QA approve the solution. Finally the same person who implemented the task merges it into main branch. This process assures that when the code is merged into main, the likelihood of a bug in production is minimal (it would be wrong & incorrect to say that there will be absolutely no bugs, period).

### When do you consider something ready to be delivered to the customer for review

In provisional plan we give application three times for customer for review and testing.
1. First time is in the end of iteration two e.g. by 21. October when the application has core use cases searching and filtering in place and can be used from GUI, but in limited scope meaning that the list of shops and categories is not complete.
2. The second time is in the end of 3rd iteration (18. November) when complete list of functionality is implemented, e.g. all stores and categories agreed with the customer and also customer feedback from first testing by customer is implemented.
3. The third time is in the end of 4th iteration (13. December) when feedback from 2. review by customer was implemented and problems found in internal acceptance testing were solved. If after that the customer clearly accepts the solution and does not provide any feedback on enhancements or missing features, bugs etc. we consider the application done (in the scope of this course), otherwise we solve address the customer feedback and repeat giving the application for testing.

### How do you gather feedback from the customer and/or end users.

We provide designs, written requirements and working prototypes and ask for feedback. We might do video calls were we go through the deliverables with customer, ask simultaneous feedback and explain our solutions. Elsewise for smaller questions/feedback/inputs we use our Messenger group.


### What is the definition of DONE on a task

For each task there is a GitHub issue. To mark it done, it should pass all the tests in pipeline, have two approving code reviews, approval from QA engineer, should be merged into main. 

# Scope
*(hours are represented after each issue as estimated/actual; if all team members participated the same time in doing the task, the estimate is multiplied by 4, for example questions for interview are done in 2h by 4 people => estimate is 2*4=8)*

**Iteration 1 (4 people, 2 weeks, 60 total estimated hours)**
- ~~[#3](../issues/3)~~ Document and determine at least 24 functional requirements **(8h/15h)**
- ~~[#5](../issues/5)~~ Document and determine at least 7 non-functional requirements **(4h/2h)**
- ~~[#7](../issues/7)~~ Prepare questions for the customer for the first meeting **(8h/8h)**
-  ~~[#8](../issues/8)~~ Create personas, scenarios and derived user stories for customer to review **(4h/3h)**
- ~~[#27](../issues/27)~~ Create Product Vision **(4h/5h)**
- First meeting with the customer **(4h/6h)**
- Communication with the customer on demand (I.e an use case is added to wiki and the client has to approve them) (4h/xh)
- Discussing the software architecture, technologies **(4h/xh)**
- Creating and updating the project issues on GitHub **(2h/xh)**
- ~~[#6](../issues/6)~~ Create project plan for iteration 1 and 2 **(8h/10h)**
- Set up Github project, repo, wiki, issues, issueboard **(2h/1h)**
- Find and analyse already existing similar websites **(1h/1h)**
- ~~[#21](../issues/21)~~ Set up backend project **(1h/0.5h)**
- ~~[#1](../issues/1)~~ Set up frontend project **(1h/0.5h)**
- Estimating the issues and tasks in team **(1h/1h)**

**Iteration 2 (4 people, 3 weeks, 120 total hours)**
- Updating wiki to include suggestions from the mentor **(3h/5h)**
- Contact with the customer **(12h/11h)**
- [customer minutes](../wiki/Customer-feedback-‐-Iteration-2) Updating customer contact records **(2h/1.5h)**
- ~~[#18](../issues/18)~~ Create Figma designs **(4h/xh)**
    - ~~[#19](../issues/19)~~ Create a design for the search page with different variants **(3h/xh)**
- ~~[#17](../issues/17)~~ Create pipeline for pull requests **(2.5h/3h)**
    - ~~[#17](../issues/17)~~ Change permissions so that a pull request needs 2 approvals (from non-authors) **(0.3h/0.1h)**
    - ~~[#17](../issues/17)~~ Make the pipeline run an initial build test on the pull request **(2.2h/2.9h)**
- ~~[#12](../issues/12)~~ Create endpoint controller in backend **(2h/2h)**
- ~~[#50](../issues/50)~~ Add initial set of APIs to the endpoint controller **(12h/15h)**
    - ~~[#46](../issues/46)~~ Add category list API for ematerjal.ee **(3h/3h)**
    - ~~[#47](../issues/47)~~ Create a service that processes the category list API request **(3h/2h)** 
    - ~~[#48](../issues/48)~~ Add search query API endpoint for ematerjal.ee **(6h/10h)**
- ~~[#11](../issues/11)~~ Collect documentation with DevTools from 'k-rauta.ee' for web scraper **(10h/12.1h)**
    - ~~[#14](../issues/14)~~ Analyse the search API (if possible) or search page HTML **(1h/1.2h)**
    - ~~[#14](../issues/14)~~ Document the results with following details in the wiki page for 'k-rauta.ee' **(0.5h/0.5h)**
        - API url or search page HTML url, sendable parameters, response body type, response body parameters (with brief explanation)
    - ~~[#15](../issues/15)~~ Analyse the HTML page/API result for products of different category **(1.5h/1.3h)**
    - ~~[#15](../issues/15)~~ Document the common information found (like name field, price field ETC. stuff that is common for all products) **(0.5h/0.5h)**
    - ~~[#16](../issues/16)~~ For ematerjal.ee-s main category 'ehitusmaterjalid', analyse every subcategory of it on 'k-rauta.ee' for the resulting HTML page/API result (if you can get one product's details with that) to see which fields are specific to that category. **(2h/2h)**
    - ~~[#16](../issues/16)~~ Document the information found on the page (for every 'ehitusplaadid' subcategory, we specify what information the search API returned) **(1h/1.6h)**
    - ~~[#24](../issues/24)~~ Create a search function that allows to search for a list of products by a keyword and optionally the category **(1h/2h)**
    - ~~[#30](../issues/31)~~ Analyse the search API (if possible) or search page HTML (1h/1h)
    - ~~[#30](../issues/31)~~ Document the results with following details in the wiki page for 'bauhof.ee' **(0.5h/0.5h)**
        - API url or search page HTML url, sendable parameters, response body type, response body parameters (with brief explanation)
    -  ~~[#31](../issues/31)~~ Analyse the HTML page/API result for products of different category **(1.5h/1h)**
    -  ~~[#31](../issues/31)~~ Document the common information found (like name field, price field ETC. stuff that is common for all products) **(0.5h/0.5h)**
- ~~[#33](../issues/33)~~ Create web scraper for 'bauhof.ee' in BE (Back-end) 
    - ~~[#35](../issues/35)~~ Create a search function that allows to search for a list of products by a keyword and optionally the category **(1h/1.5h)**
- ~~[#45](../issues/45)~~ Create main view in FE (Front-end) **(8h/1.8h)**
    - ~~[#38](../issues/38)~~ Create a sidebar that shows building material categories **(3h/1h)**
    - ~~[#39](../issues/39)~~ Add a logo placeholder to the main view **(1h/0.2h)**
    - ~~[#40](../issues/40)~~ Add an illustrative picture/ad placeholder on the main view **(1h/0.1h)**
    - ~~[#41](../issues/41)~~ Add the search bar component to main view **(3h/0.5h)**
- ~~[#42](../issues/42)~~ Create search results view in FE **(5h/5h)** 
- ~~[#54](../issues/54)~~ Fix pipeline not working properly **(1h/2.3h)**
- ~~[#62](../issues/62)~~ Fix web scrapers' search APIs not returning all available products **(3h/3.5h)**
- ~~[#63](../issues/63)~~ Refactor krauta and bauhof services **(2h/2h)**
- Creating new issues for iteration 3, updating wiki (3h/3h)

**Iteration 3 (4 people, 4 weeks, 128 total hours)**
- Goal: Products are queried from ~~all stores~~ **4 stores** determined by customer, each product entity has information about locations and stock availability, FE is tested together with customer, customer is assisted with finding suitable infrastructure and application is set up there
- Tasks (estimate/real time):
    - Contact with the customer **(12h/10h)**
    - [customer minutes](../wiki/Customer-feedback-‐-Iteration-3) Updating customer contact records **(2h/1.5h)**
    - ~~[#65](../issues/65) Make finding products use multithreading **(3h/Xh)**~~ moved to Iteration 4
    - ~~[#70](../issues/70) Make UI look exactly like on figma prototype **(1h/2h)**~~
    - ~~[#71](../issues/71)~~ Make UI provide user feedback about search being in progress while fetching products **(0.5h/1h)**
    - ~~[#72](../issues/72)~~ Implement an extra check that product title contains the keyword **(1h/1.5h)**
    - ~~[#73](../issues/73)~~ Add store logo to each product in the product view in Figma **(1h/0.2h)**
    - ~~[#74](../issues/74)~~ Implement search functionality & location parsing for store 'www.espak.ee' **(12h/7.5h)**
    - ~~[#75](../issues/75)~~ Implement search functionality & location parsing for store 'www.decora.ee' **(12h/14h)**
    - ~~[#81](../issues/81)~~ Update Figma prototypes to include location data **(6h/4h)**
    - ~~[#82](../issues/82)~~ Update 'www.k-rauta.ee' scraper to fetch location data **(5h/7h)**
    - ~~[#83](../issues/83)~~ Update 'www.bauhof.ee' scraper to fetch location data **(5h/7h)**
    - ~~[#84](../issues/84)~~ Create location filters & location dropdown in front-end **(7h/12h)**
    - ~~[#85](../issues/85)~~ Set up infrastructure for the website **(4h/10h)**
    - ~~[#86](../issues/86)~~ Update pipeline to containerise the apps & push them to dockerhub **(2h/3h)**
    - ~~[#88](../issues/88)~~ Fix incorrect exception handling in K-rauta service **(0.1h/0.1h)**
    - ~~[#91](../issues/91)~~ Fix Bauhof service not encoding query correctly **(0.05h/0.05h)**
    - ~~[#98](../issues/98)~~ Update categories and subcategories for ematerjal.ee **(0.5h/0.6h)**
    - ~~[#101](../issues/101)~~ Improve invalid unit error handling **(0.2h/0.1h)**
    - ~~[#102](../issues/102)~~ Use String to keep stock quantity **(0.2h/0.2h)**
    - ~~[#104](../issues/104) Add Google Maps information for every store location **(0.2h/Xh)**~~ moved to Iteration 4
    - ~~[#108](../issues/108)~~ Improve espak.ee search speed & implement search by category functionality **(4h/3h)**
    - ~~[#109](../issues/109)~~ Update category mappings for bauhof, krauta, decora, espak  **(0.5h/2h)**
    - ~~[#110](../issues/110)~~ Fix query injection problems with ESPAK and Decora web scrapers **(0.5h/0.3h)**
    - ~~[#136](../issues/136)~~ Implement category search FE **(3h/5h)**
    - ~~[#138](../issues/138)~~ Fix Decora & ESPAK category search not working **(1h/0.7h)**
    
- Testing
    - Test the application together with customer, register all bugs and areas for improvement in documentation and issue tracker
    - Conduct the [UC-1](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Use-cases#use-case-1) and [UC-3](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Use-cases#use-case-3) testing
    - Conduct the [UC-2](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Use-cases#use-case-2) testing for categories
    - Constantly cover all new code with unit and integration tests

- Deliverables
    - New version of application that provides search results from 4 stores (k-rauta.ee, bauhof.ee, decora.ee, espak.ee)
    - Feature that each result has location and availability information included
    - Filtering by category works for all stores included in this iteration
    - Infrastructure is found and application is set up there

### Iteration 4 (4 people, 4 weeks, 128 total hours)
- Goal: All 8 shops are supported, Proof of concept for optional category specific filtering functionality for categories determined by customer, make finding products use multithreading to speed application up, google maps link for locations, fix bugs found in iteration 3, migrate application hosting to customer's AWS account.

- Tasks (final list, if not considering bug fix issues that might rise during Iteration 4)
    - ~~[#76](../issues/76)~~ Implement search functionality & location parsing for store 'www.puumarket.ee' **(12h/Xh)**
    - ~~[#77](../issues/77)~~ Implement search functionality & location parsing for store 'www.ehomer.ee' **(12h/Xh)**
    - ~~[#79](../issues/79)~~ Implement search functionality & location parsing for store 'www.ehituseabc.ee' **(12h/Xh)**
    - ~~[#80](../issues/79)~~ Implement search functionality & location parsing for store 'www.bauhaus.ee' **(12h/Xh)**
    - ~~[#65](../issues/65)~~ Make finding products use multithreading  **(3h/5h)**
    - ~~[#104](../issues/104)~~ Add Google Maps information for every store location **(0.3h/Xh)**
    - ~~[#129](../issues/129)~~ Create new endpoint in BE for filtering products with related logic **(16h/Xh)**
    - ~~[#130](../issues/130)~~ Create category specific filters in FE **(8h/Xh)**
    - ~~[#131](../issues/131)~~ Expand /categories endpoint to also include filters **(8h/Xh)**
    - ~~[#116](../issues/116)~~ Set up AWS server with customer, connect it with his dns name ematerjal.ee **(8h/Xh)**
    - ~~[#107](../issues/107)~~ Add mocking to K-rauta product service related tests **(2h/Xh)**
    - ~~[#132](../issues/132)~~ Improve KRauta and Bauhof Location fetching time **(4h/Xh)**
    - ~~[#139](../issues/139)~~ Improve searching by category without keyword **(4h/Xh)**
    - ~~[#141](../issues/141)~~ "Search in progress" indicator wheel stops to early **(1h/Xh)**
    - ~~[#142](../issues/142)~~ Clear the search keyword form if a new category is selected **(0.5h/Xh)**


   
- Testing
    - Test the application together with customer again, register all bugs and areas for improvement in documentation and issue tracker, fix them asap
    - In addition to automated E2E tests already in place for [all use cases](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Use-cases), test all of them manually at least once
    - Constantly cover all new code with unit tests, extend E2E tests where appropriate

- Deliverables
    - Remaining 4 stores have been implemented (puumarket.ee, ehituseabc.ee, ehomer.ee, bauhaus.ee)
    - Each store in search result's location list has a link to google maps showing location of that store
    - Category specific filters are shown when category is selected, when selected they effectively filter the search results list showing only the relevant products specified by filter
    - Hosting the application is migrated to customer's AWS account, the application is accessible by visiting ematerjal.ee
    - Stable version of application, that is thoroughly tested and has all known bugs and areas for improvement addressed is released at the end of iteration
