# Iteration 1
We held a meeting with our team to discuss which questions should we ask during the first meeting with the customer. After the meeting, the main project plan was created. When basic back-end functionalities were implemented by Madis and Mattias, front-end and back-end integration could then be implemented, such as fetching categories and subcategories. Basic search header, search result price sorting were also implemented.
![image](https://github.com/user-attachments/assets/acb5dc3e-6181-4af7-a446-39cf50fe79b2)

# Iteration 2
In iteration 2, I set up the web application to AWS EC2 and implemented automatic Docker image building and pushing to Docker Hub. I made a step by step guide how to set up the application to AWS EC2 from a fresh account.
![image](https://github.com/user-attachments/assets/bae037b7-c0b0-47f4-9869-e4bc870305f5)
![image](https://github.com/user-attachments/assets/39d47b9a-8b1d-4552-9cd4-cf29c5d5b747)

# Iteration 3
This iteration I started researching and experimenting ways to make the search performance better, such as using multithreading. I also implemented location filters in the front-end and also made use of GitHub Actions to automatically deploy the web application to AWS when a pull request was closed and the code merged to the main branch. Testing the autonomous deployment was complicated and in order for it to work as intended, it was best to test it in the main branch. 
![image](https://github.com/user-attachments/assets/c68f675f-ec0e-4022-981b-c9391cfe1df1)
![image](https://github.com/user-attachments/assets/c7d10653-702c-49dc-8771-c2b1a25c6a52)
![image](https://github.com/user-attachments/assets/e8f3eb4f-76a3-4e5a-81b2-fc3a8849690c)

# Iteration 4
In the final iteration, I managed to drastically improve the product search performance by using asynchronous requests. Category search filters were implemented, alongside of some new features the customer wanted in the front-end, such as the search footer. During the final meeting with the customer, I set up the web application to the customer's AWS and linked the domain ematerjal.ee to it. The customer wanted to not make the website fully public yet, so the domain redirects to google.com right now. Also made changes and improvements to the front-end during the meeting, such as tweaks to the location filtering and layout of the filters and displaying a message when no products were found in a filtered location.
![image](https://github.com/user-attachments/assets/ed31a741-c6c0-425c-afe2-e27e9514a7c2)
