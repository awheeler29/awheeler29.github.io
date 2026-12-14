Enhancement- Databases

Artifact Description

The artifact I selected for my database enhancement is my Grazioso Salvare project, which I originally developed in my Client
Server Development class. The purpose of this project was to develop an application that allowed users to access and manage 
animal shelter records stored in a MongoDB database. Throughout this project, I gained experience working with Python, MongoDB,
and CRUD operations, which include creating, reading, updating, and deleting database records. For my capstone project, I 
decided to revisit my Python CRUD module to improve its database security, input validation, error handling, and overall 
reliability.

Justification for Inclusion in My ePortfolio

I selected this artifact for my ePortfolio because it demonstrates my understanding of database management and my ability to 
identify and improve potential security vulnerabilities within an existing application. Databases are an important part of 
many technology environments, making it essential to understand how information is stored, accessed, managed, and protected.

My first enhancement focused on improving database security. In my original code, the database username and password were 
hardcoded into the code. This presented a potential security vulnerability because anyone with access to the source code 
could view the credentials. To address this issue, I implemented environment variables to store and retrieve the database 
credentials outside of the source code. I also added validation to ensure that credentials are provided before attempting to 
establish a database connection.

My second enhancement focused on improving the validation and error handling of my CRUD methods. I modified the create method
to ensure that the data being submitted contains information and is in the correct format. I enhanced the read method to 
validate search criteria and provide a message when no matching records are found. I also improved the update and delete 
methods by preventing empty queries from being submitted. In the original code, an empty query could result in every record 
being updated or deleted. Adding this validation reduces the risk of accidental data loss or modification. Additionally, I 
replaced detailed database error messages with more general messages to reduce the possibility of exposing sensitive 
information.

These enhancements demonstrate my ability to evaluate existing software, identify areas for improvement, and implement 
solutions that improve database security and reliability.

Course Outcomes

Through this enhancement, I addressed the computer science program outcome involving the use of well-founded techniques, 
skills, and tools to implement computing solutions that deliver value and accomplish industry specific goals. I demonstrated 
this outcome by using Python, MongoDB, and input validation techniques to improve the functionality and reliability of my 
database application.

I also addressed the course outcome involving developing a security mindset that anticipates potential vulnerabilities, 
mitigates design flaws, and protects the privacy and security of data and resources. Removing hardcoded credentials, 
implementing environment variables, and adding safeguards to my CRUD methods allowed me to demonstrate my understanding of 
secure programming practices.

I believe I made good progress towards the course outcomes I intended to demonstrate through this enhancement. However, due to
limitations involving access to my original database environment, additional testing would be needed to fully verify database
authentication and successful database transactions.

Reflection on the Enhancement Process

Throughout the enhancement process, I gained a better understanding of the importance of database security, data integrity, 
and input validation. When I originally developed this project, my primary focus was ensuring that the CRUD operations 
functioned correctly. Revisiting the project allowed me to look beyond basic functionality and consider how the application 
could be improved from a security and reliability perspective.

One of the most important things I learned was the importance of keeping sensitive information separate from source code. 
Implementing environment variables helped me understand how database credentials can be managed more securely, especially when
sharing projects through platforms such as GitHub. One challenge I faced during the enhancement process was testing database 
authentication. My original project was developed using MongoDB through the school's Codio environment, which I no longer have
access to. I used Visual Studio Code to complete my enhancements and installed PyMongo on my computer to attempt to establish 
a database connection. However, I received an authentication error when attempting to connect. Since I could no longer access
my original Codio environment, I was unable to verify the original database configuration or successfully authenticate.

To work around this limitation, I tested the input validation of my enhanced CRUD methods without establishing a live database
connection. These tests focused on submitting empty data, invalid search criteria, and empty update and delete queries.
Although I was unable to fully verify database authentication or successful database transactions, this experience helped me 
understand the importance of database configurations, troubleshooting, and adapting testing methods when technical limitations
arise.

Overall, this enhancement strengthened my understanding of database management, secure coding practices, and the importance of
protecting data. As someone who is interested in pursuing a career in network engineering or data center operations, I believe
understanding how information is accessed, managed, and secured is essential. The skills I gained throughout this enhancement 
will be valuable as I continue developing my technical knowledge and pursuing my career in the technology industry.
