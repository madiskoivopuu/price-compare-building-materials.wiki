### 1. **What went well**

a. **Team and collaboration**

The teamwork worked out very well, we had clear areas of responsibilities like Aleksander doing FE, Jaan DevOps and FE, Madis and Mattias BE. All the teammates took care of their responsibility area developments on time and proactively and in a motivated manner. 

Big decisions were made as a result of discussion. Also at the beginning we had communication issues with the customer which we managed to overcome and effectively include him to our workflow so that he constantly provided us with business input timely when it was needed, whenever a new issue was merged to main the DevOps processes automatically deployed them to server where customer was able to test it and instantly give feedback as a new feature was released. The communication with customer was respectful from both sides and we effectively managed to get into the same page with him.

b. **Project development process**

The most difficult and problematic stage of our development process was the initial elicitation stage where we had some doubts on doability of certain features requested by customer and thus the customer became unhappy. Also we had some uncertainties with use cases whether the category-only search should be included and if the main keyword-only use case should be dropped or not. Those uncertainties cleared out only in later stages when customer was able to test the application early versions.

The architectural design planning process went smoothly, we did not have to reconsider our architecture later, the initial plan was as optimal as possible for our solution.

The UI design and wiremocking went also quite smoothly, the customer provided us with clear prototype in excel which Aleksander turned into wiremock and was quickly approved by the customer, only few changes were made in later stages.

Each team member focused on their domain (front-end, back-end, DevOps). Every change had a corresponding issue and branch, but occasionally multiple issues got merged into one branch, which complicated pull requests. Regular code reviews helped us detect bugs and maintain consistent design patterns. Automated unit tests gave immediate feedback when something broke, which minimized manual testing overhead. When code was merged into main branch via a pull request, the application was automatically built into a Docker image and deployed to Amazon Web Services EC2 virtual machine, that was accessible to all members of this project. 

The technical testing was mainly taken care of by the automated tests. Unit tests ensured that backend components behave as expected, if we broke any functionality we saw it immediately from the failing build or pipeline so we did not have to find this out by testing manually or once the broken application was merged to main.

We had E2E tests to verify that the basic functionalities in UI are in place, that the keyword and category searches work, that the location and category-specific filters exist and are functional and that all the expected categories are visible and clicking them opens category search. Still they might not be complete from the functionality verification perspective because they depend on 3rd party websites, to ensure independence and to be able to validate search results data like location, price and availability we should have mocked the requests to external stores which from workload perspective was too heavy.

To compensate mentioned issue at the end of iteration 4 acceptance tests based on use cases and non-functional requirements verification tests were conducted.

Also the customer constantly business-tested our versions and approved the final version.




### 2. **What should have been done differently**

a. **Team and Collaboration**

- More and longer meetings or communication with the customer in the beginning to more effectively find out what the customer expects and to explain why and what we are able to deliver in the scope of this course.
- Better explanations to the customer as to why some features can not be implemented. With some features he was very insistent on us developing those, even though it would not be doable within the 600 person hours since it would require too much research and leave no time for other core functionalities.

b. **Project development process**

- Sometimes there where mistakes in following the defined processes, for example not opening an issue for a development though we agreed to have an issue for every change in code. Also branch naming rules where sometimes not applied correctly, sometimes several issues where solved in one branch and pull request though the intention was one issue - one branch - one pull request to keep the VCS clean.



### 3. **What we learnt**

   - CI - setting it up ourselves
   - Elicitating requirements from the customer is always ongoing process- new ideas come up from customer during the process, especially if you make a prototype available to customer they might reconsider some requirements if the have a chance to test out it. Also it is a constant learning process, customers are different.
   - System (BE/FE) design - during the first few iterations, it was very difficult to imagine how the application would have to be built to accommodate the customer's wanted stores (8 of them) and how to make it easy to add additional stores in the future. However, during iteration 3-4, when we had a better idea of SOLID principles, it made it easier to design a system that can easily be changed and extended.

### 4. **Customer's opinion**

- Customer plans to continue developing the product after about a month, add more filters, categories, he said that the technical foundation is in place and needs now business side working
- Customer wants to meet the team face-to-face to discuss possible involvement in future developments
- Customer is not yet making the product available from ematerjal.ee domain as he does not want to provide the early version with less functionality to the general public

**Personal summaries**
* [Jaan](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Summary-%E2%80%90-Jaan)
* [Madis](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Summary-%E2%80%90-Madis)
* [Mattias](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Summary-%E2%80%90-Mattias)
* [Aleksander](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Summary-%E2%80%90-Aleksander)
