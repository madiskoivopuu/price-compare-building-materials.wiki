# 16/10/2024
## Reconsideration of project scope, feature questions
We prepared a [document](https://docs.google.com/document/d/1L7vACa-Y7CVCep0b2z0qMgx8KgBj-TR0RDGj0CJ4JWY/edit?tab=t.0) with our questions in it for the client. The questions are mainly about what to implement for iteration 3 and 4 and how to implement those features. The file also contains the project plan for iteration 3 and 4, which we want the customer to read through and approve or give feedback.

![image](https://github.com/user-attachments/assets/afe13ba2-15d2-4a62-94df-014c05514c47)

The customer notified us that he will need more time to give concrete answers to these questions. He mentioned that it would be done by the end of the week.

![image](https://github.com/user-attachments/assets/09af6b86-8c7a-48be-8254-46365b883a72)

# 20/10/2024
## Answer to the docs sheet
The customer notified us that he has answered our questions written [here](https://docs.google.com/document/d/1L7vACa-Y7CVCep0b2z0qMgx8KgBj-TR0RDGj0CJ4JWY/edit?tab=t.0)

![image](https://github.com/user-attachments/assets/e08467bf-7b1f-4572-87c6-34ab7fc60638)

# 21/10/2024 - 23/10/2024
## Plans for following weeks, proposal of a meeting for setting up infrastructure
We've told the customer about what we will be working on for the next few weeks. We also proposed a time for a video meeting to talk about setting up the infrastructure.

![image](https://github.com/user-attachments/assets/85832517-ce8b-4fa0-9470-34e32d575336)

# 24/10/2024
## Response from customer to the meeting proposal

The customer told us that he is not available at the proposed time, so he suggested another time. Since none of us are available at that time, we decided to make a Google Docs file which contains instructions on setting up an AWS EC2 instance (the hosting provider we chose). However, we also asked whether the client is fine with this free solution, as Amazon does require you to input your credit card details to use the free EC2 instance.

We also notified the customer that espak.ee will soon be added to the list of stores available on ematerjal.ee.

![image](https://github.com/user-attachments/assets/9f88e1a5-39b8-4104-85f5-1c9dfe3f729f)

## Requesting approval for frontend update
We now give feedback to the user in the form of a spinner icon when the search is in progress. We asked the client for his approval.

![image](https://github.com/user-attachments/assets/78e60f99-e7af-48a0-99a8-b45def64d297)

## Approval from customer, additional questions about hosting
The customer was happy with the search bar solution. However, he wants to use veebimajutus.ee to also host the servers. We asked him a follow-up question, so we can determine whether he has any servers we could access to set up the web app.

![image](https://github.com/user-attachments/assets/752c1a82-1961-477c-a044-5f2e1014f04b)
![image](https://github.com/user-attachments/assets/ae45c363-f2b8-40c0-933e-8dac7e7db489)

He told us that he will respond with the details later.

![image](https://github.com/user-attachments/assets/2d7e4018-216f-422e-89e8-f35fa6c0808c)

# 26/10/2024
## Response to the hosting question, notification about demo on Zoom
The customer told us that he does not have a web server available for his current plan. We told him that he will need to update his hosting plan to use veebimajutus.ee servers. We also notified him of the demo session taking place on 30th of October, to which he responded that he will participate.

![image](https://github.com/user-attachments/assets/015183a6-195a-4207-8b2f-373992af3e2a)

# 27/10/2024
## Response to the hosting question 2
The customer upgraded his plan and gave us the login details to the server. We tested that they work.

![image](https://github.com/user-attachments/assets/30f9e990-446a-4e70-b4c9-bfcfb6df80fe)

# 29/10/2024
## News about the server (hosting plan)
We told the customer that the website was set up on Jaan's AWS instance, since veebimajutus.ee did not give us root access to the VM. Root access is the only way we could set front- and backend up properly. The VM was also using FreeBSD, which lacks many of the features a Linux server has, thus we had to use AWS. We also notified the client about these issues with veebimajutus.ee VM.

![image](https://github.com/user-attachments/assets/dacd7f73-38cf-4f2b-af8d-b9e4246acb7f)

# 30/10/2024
## Demo reminder, a mini discussion about project plan
We reminded the customer about the demo session and sent him a link to Zoom (through Google Sheets). We also told him briefly what we will be working on this week.

![image](https://github.com/user-attachments/assets/25ab4168-15c9-4657-92bd-a7c097375a07)

The customer will soon begin testing the website, which is great. 

After this, we also told him that due to this course's requirements, we need to change the project plan a bit & work on categories in this iteration. This is because all use cases need to be implemented and thus filtering products by category needs to work. Since mapping the categories will take a significant amount of time (not coding time, but going through all the stores and mapping each category, encountering potential problems like the category not existing on the shop etc.), we will need to leave the implementation of the 4 stores in iteration 4.

![image](https://github.com/user-attachments/assets/fa9287f9-52c0-4219-856d-fa218295bb58)
![image](https://github.com/user-attachments/assets/3b379646-20af-43d3-8a39-c03cf0918cfd)

Customer also told us that at the end of the presentation, we brought out the feature that differenciates this project from other similar ones (see ehitusmaterjal.ee, hinnavaatlus.ee).

# 31/10/2024
## Request for category mapping feedback
Due to the plan change, we've started working on mapping ematerjal.ee categories to store categories. Currently, this functionality is being worked on for decora.ee, but since we are developers, not contractors who know everything about building material categories, we might make mistakes during the mapping process. For this reason, we asked the customer to give us feedback for the mapping process. We've sent him a [document](https://docs.google.com/document/d/1qG4P8SDlk-aFhUETSI2NKBzeg9abLqw98QOA9W-Lu9Y/edit?tab=t.0#heading=h.rpnehshwyk), where the mapping information for decora.ee will be held, and the customer has to give feedback (what's wrong, what needs reworking etc). The same document will be constantly updated until all the categories are properly mapped

![image](https://github.com/user-attachments/assets/b2f85962-9e46-4438-8ee9-2d9901959804)

# 02/11/2024
## Response to category mapping feedback, asking customer to map categories
Lenar told us that he will spend the next week adding comments to the category mapping Google Docs file. He also told us that he limited the categories up to "Fassaad" main category.

![image](https://github.com/user-attachments/assets/cdf0e3ce-0eed-426f-9f7a-e986bbe094bb)

Mattias notified him, that this mapping process is business input - basically, developers are not meant to go through building material stores and then figure out which ematerjal.ee category corresponds to which <store>.ee category, we don't have sufficient knowledge for that. He made a request to the client to map the categories in the Excel file that the client shared at the very first iteration, so that we can speed up the development process (less errors too, since the client knows more about building material categories).

![image](https://github.com/user-attachments/assets/0af15eb5-49be-4cbc-85bc-9700d9b53733)

# 03/11/2024
## Customer's response to category mapping
The customer agreed to do it and got a lot of categories mapped for these stores: decora.ee, espak.ee, bauhof.ee
He also asked a few additional questions about the priorities of filters and category mappings, to which Mattias responded with "we will need to figure out how to get it working in the backend"

![image](https://github.com/user-attachments/assets/ffff3865-7f85-4603-a787-85e93b123a6b)
![image](https://github.com/user-attachments/assets/2eec92be-1fa1-467f-b866-b430c1cc8efa)

# 04/11/2024
## Customer notified about category mapping update
The customer notified us, that the category mapping has been finished for 3 stores. We told him to add comments for each category, in case additional checks are needed.

![image](https://github.com/user-attachments/assets/9c04eb53-0eb7-4965-a6d8-9976de3957c7)

# 07/11/2024
## Customer questions
Customer asked us, whether his feedback is needed so we can continue with some task. We tell him that k-rauta.ee categories need to be mapped so we can fully implement category selection. He is unable to access k-rauta.ee from Australia, so that is why those categories have not been mapped.

![image](https://github.com/user-attachments/assets/25a8924d-dffa-4748-a14f-278014e2995d)

We agreed to map them ourselves.

![image](https://github.com/user-attachments/assets/98dadfd8-c691-498c-ae16-6a6b0e7344d6)

## Location filters added notification
We notified the customer that location filtering is now available for stores that return location & stock info. The rest of the stores will get location & stock info by the end of the week.

![image](https://github.com/user-attachments/assets/54c7d847-8282-4634-81e0-3f64c15f16b3)

The customer also gave some feedback & asked a few questions.

![image](https://github.com/user-attachments/assets/e8e7e479-c424-4ea5-ae65-c1e9f628aaf6)

# 08/11/2024
## Answers to customer's questions
Mattias said that feedback 1) and 2) will be used to update the product, 3) is a functionality that is being developed. We also told the customer how "Võrdle" page would work (basically, after search query finished, he wanted us to show the product first and after clicking on it, all stores that sell the product .. we already have previously told the customer that it wouldn't be developed this way, but we went over it quickly again)

![image](https://github.com/user-attachments/assets/9c65a653-3e77-4734-9980-461314d4deff)

# 09/11/2024
## Design related questions from us
Mattias asked a few questions from Lenar regarding how to handle some functionalities (e.g what to do with unmapped categories, how to force the user to use category filters).

![image](https://github.com/user-attachments/assets/d31cd56d-9769-4479-84ee-9eca9121e6a3)

# 10/11/2024
## Customer response to design questions
The customer told us to drop unmapped categories, and also responded to the category selection question with a clarification question (how do we currently plan on forcing users to select a category).

![image](https://github.com/user-attachments/assets/3dbbccbb-c704-4c4d-827c-49fb7265249c)

After that, Mattias and Lenar had a small discussion where these things became apparent:
1) Trying to execute a search without category selected should show an error like "Please select a category"
2) Selecting only the category should load products related to that category

![image](https://github.com/user-attachments/assets/3dbb76e5-0a18-48ca-8be9-aa36a5249066)

# 11/11/2024
## Customer updating us about his category mapping process
Customer told us that a few more categories had been mapped for the stores. Mattias responded with the list of functionalities that will be ready by the end of the iteration.

![image](https://github.com/user-attachments/assets/73ca4512-be61-455d-a5f3-0a3730f7da2e)

# 12/11/2024 - 13/11/2024
## Progress update from us, design questions
We updated the customer about the progress of the project. Mattias, Aleksander and Lenar had a longer discussion about how to design the category search. 

![image](https://github.com/user-attachments/assets/c27da2fd-e894-4855-bf96-fb79896c03e9)
![image](https://github.com/user-attachments/assets/cab288f8-f700-442e-a20c-154d87a89b62)

The result of the discussion was that:
1) category selection will not be mandatory, but optional
2) due to the previous point, the "search by keyword" use case will actually not be dropped, since some users might want to do a quick search instead of having to select a category for a product. 

# 17/11/2024
## Updating customer about new version
Ematerjal.ee was updated to a version which supports the new [category select use-case](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Use-cases#use-case-4-new-since-iteration-3)

![image](https://github.com/user-attachments/assets/d4254d24-124f-473d-8e6a-99de0c769c4f)


