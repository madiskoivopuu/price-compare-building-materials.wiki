Records of the team's contact with the customer & his responses. \
**NOTE:** The communication with customer is in Estonian as the team members and the customer are all native Estonian speakers. In case any conversation needs translation, you can use GPT to translate the images or ask team members help, including all the translations here would make the page too big with images.
# 07/10/2024
## Feedback for the ematerjal.ee home page prototype
The prototype at the time of sending it to the customer looked like this.
![image](https://github.com/user-attachments/assets/bf042dc0-39bc-410d-a1b0-cbf14fc5b152)

This is the response we got from the customer:

![image](https://github.com/user-attachments/assets/f5d61010-e719-4131-a0ed-e82dee707104)

Translated to english, the customer wants:
1) the filters are to be aligned horizontally on top of each other (1 filter, <2 rows); 1st row will be the title of the filter and 2nd row will have a list of possible selections
2) search bar should be full width and instead of "Otsi midagi" have "Otsi toodet" in it
3) add units to width x height (TO BE DETERMINED WHICH UNITS TO USE WITH THE CUSTOMER!!!)
4) an arrow on the side (AGAIN TBD, RIGHT OR LEFT SIDE) of the main category, works like an accordion and clicking on it shows subcategories

For TBD items, we will send the customer a message in Messenger and ask him to clarify those details.

# 09/10/2024
## Extra feedback to the design of search page
We asked the following questions: 

![image](https://github.com/user-attachments/assets/6a010950-00e9-49c8-a16b-be5901d2d7fa)

This is the response from the customer:

![image](https://github.com/user-attachments/assets/808f01a3-f351-4b1d-96f1-ff16a35d8ccf)

He wants/allows the following things:
1) the category expansion arrow to be on the right side
2) allows us to use a scrollbar for the categories sidebar 
3) the units for filters should be millimetres 'mm'

## Feedback for mapping out k-rauta.ee veneer quality filters to ematerjal.ee's ones
The values on k-rauta.ee's website are different and it is not that easy to map them. Not that we should be doing it as developers.
We asked the client about this.

![image](https://github.com/user-attachments/assets/9325500a-e1ca-452f-a500-c178b4bf723f)

This is the response from the customer (after points 1, 2, 3):

![image](https://github.com/user-attachments/assets/808f01a3-f351-4b1d-96f1-ff16a35d8ccf)
1) For the height ('Läbimõõt') filter, it should leave out all products smaller or bigger than the value of the filter. Basically, filter's value has to equal to the height of a product.
2) Width x Height should only display results with the exact same measurements.

# 10/10/2024
## Additional questions about mapping Ematerjal.ee Ehitusplaadid subcategories to K-rauta ones
After trying to document more subcategories, only one could be mapped out to K-rauta. Many others had issues, which were addressed to the customer. Then we asked the customer how to proceed with fixing those.

These are the questions:

![image](https://github.com/user-attachments/assets/22f3b223-643c-4d0e-82cb-147ba11c5062)

The customer promises to give us the response by 13th of October, which he has done.

![image](https://github.com/user-attachments/assets/8cd67abd-3725-466c-abd8-f0410bfc8817)

![image](https://github.com/user-attachments/assets/ba3db3c7-5c5a-4520-80fc-32f3c218830f)
His response notifies us that he has updated some of the filters. He also mentions how we should map ematerjal.ee categories to k-rauta.ee ones.


# 12/10/2024
## Reconsidering project scope, video meeting with customer proposal
Since it has become obvious for the team that implementing very detailed filters for each category will take up too much of the time, we have to reconsider what we can implement with the two remaining months. Creating the filters for one subcategory is a lot of work for us and the customer, because: 1) getting category specific info for filters requires us to scrape HTML instead of API, which requires extra documentation, 2) some shops do not have the info available that a filter requires and 3) every time we ask the customer about how to solve filter related problems, it puts additional workload on him, delaying the implementation of the filters. Thus we proposed a meeting time to the customer to reconsider the project scope. We could not foresee some of the issues with the filters early on in the project.

![image](https://github.com/user-attachments/assets/d37073ff-5a56-4843-aba8-5330db20f7ed)

Customer response:

![image](https://github.com/user-attachments/assets/8355de3b-5867-4057-a7d2-76d986db385f)

He agreed to join the meeting at Tuesday 12 AM (GMT+3).

# 15/10/2024
## Meeting with the customer in Zoom
In this meeting, we discussed the following topics:
1) Which functionalities in which order should be implemented with the 2 months we have?
2) How should we go with implementing locations?
3) How does the website infrastructure work, where is it hosted?
4) Explained that it is not possible to get better results than what the stores give us. We will try our best

Main points:
1) Core stores (specified by Lenar). Implement location filters. Then implement category mapping. Category specific filters shall be the last task, but we should get at least one very specific filter for one subcategory working (like Ehitusplaadid->Kipsplaat specific filters).

2.1) Products should have location data, which users can use to filter products by city.

2.2) There should be a link that shows the store's location for a product (after filtering by city)

2.3) If client doesnt select the city from filters & product doesn't have city location, then just show the product but with city as 'Missing'

3) "Veebimajutus" is the host, need to figure out how to set up servers.

4) Client approved the current look of the frontend, also approved this paper prototype, but he will make his own version of it in Excel.

![image](https://github.com/user-attachments/assets/50f93e1b-c399-46ab-8595-5c51d4159cd9)
![image](https://github.com/user-attachments/assets/b319e97f-de07-4423-8324-378bb8fc66fb)

5) "Otsi toodet" should recommend a category based on the search input, if user has not selected a category yet.


# 16/10/2024
## Mentoring session
Main points:
1) as the customer has given notice that he might want the core use case (nr 1) not to be implemented in the inital way agreed on 24.09 meeting (also seen in the meeting record [here](https://github.com/madiskoivopuu/price-compare-building-materials/wiki/Customer-feedback-%E2%80%90-Iteration-1) ) we will still deliver that use case for iteration 2 but will drop/change that if we get later more detailed information from customer and he clearly wants to drop/change that.
2) We will have more meetings and communication with customer to get to the same page about what functionalities and how should be delivered. Preferrably as soon as possible and we will notify the mentor about outcomes.