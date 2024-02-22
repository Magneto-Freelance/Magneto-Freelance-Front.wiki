Welcome to the Magneto-Freelance  wiki!

***

_**1.Introduction**_

> **1.1 Purpose**
> Our purpose with this project is to create a website that improves the job search process for freelancers and helps employers find freelancers with the skills they need.

**1.2 Scope**

> a) Product Name: Magneto Freelance.
> b) The product will include login and registration features for both freelancers and employers. Freelancers will be able to showcase their portfolios and provide links to their social networks, enabling employers to contact them and display job vacancies.
> c) Our objective is to develop a robust Magneto extension, ensuring that freelancers and employers feel comfortable and secure while using our product.
> d) High-Level Architecture Link:https://www.canva.com/design/DAF83g7Ly9A/7qfNuBf5ecgU8vZQ1ccWGw/edit?utm_content=DAF83g7Ly9A&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton

**_1.3 Product Overview_**

_1.3.1 Product perspective_

a) The system will have five interfaces: the main page (the job offers page), the log-in page, the registration form, the chat interface, and the page displaying the freelancer's portfolio.

b) Users will have access to all interfaces and will interact with forms and the chat feature.

c) The hardware employed is a cloud server.

d) The front-end will be developed using NEXTJS, and the backend will be implemented with FASTAPI-PYTHON.

e) Communication will involve an integrated chat system for both employers and freelancers.

f) The database utilized is MongoDB.

g) CRUD operations will be performed with MongoDB.

h) The application will be accessible on both computers and mobile devices.


_1.3.2 Product functions_

The product's function is to showcase freelancers' portfolios, display job vacancies for employers, and facilitate communication through an integrated chat feature on the website between freelancers and employers.

**1.3.3  User characteristics**

Our objective users are individuals working as freelancers seeking job opportunities, as well as employers searching for freelance professionals.

**1.3.4 Limitations**

a) Our regulatory policies will require freelancers to publish a portfolio showcasing genuinely completed work. In case of fraud, their account will be banned.

b) The system must respond to and load each page in at least 2 seconds.

c) The system should integrate with LinkedIn and GitHub.

d) The system will retrieve information from the backend and load the frontend in parallel.

e) A weekly review of the progress made with the product owner will be conducted.

f) Users will be able to type and click within the application, and the application will be responsive.

g) None

h) The system must be scalable, secure, have good usability, and be fast.

i) Highly critical.

j) Two-factor authentication.

k) Users must have education or qualifications in the field they are seeking employment.

**_1.4 Definitions_**

Frontend:

Backend:

Scalable

Usability

Responsive

Two-factor authentication

Reliability

_**2. References**_

a) The input and output data will consist of portfolios and job vacancies entered by users and stored in the database.

b) Our main inspiration will be the Magneto website: https://www.magneto365.com/es

c) The software must address the challenge freelancers face in finding jobs that match their needs.

d) The application should be compatible with both computers and mobile devices. Two-factor authentication will operate by sending a code to the user's registered email and requesting input.

_**3. Specific requirements**_

**3.1 External interfaces**

**1. **
**Main Interface:**

Item Name: Home Page

Purpose Description: Display job offers from employers in various fields, showcase the company name (Magneto Freelance), and provide buttons to access the login and registration forms.

Source of Input or Destination of Output: Information about employers job offers
.
Valid Range, Accuracy, and/or Tolerance: The page should load within a maximum of 1 second.

Units of Measure: Seconds.

Timing: The page load should be completed within 1 second.

Relationships to Other Inputs/Outputs: Connections to the database to retrieve information on employers job offers.

Screen Formats/Organization: Clear and attractive design highlighting job offers and the employer name.

Window Formats/Organization: Single window for the home page.

Data Formats: Information about employers job offers in readable and appealing formats.

Command Formats: Navigation buttons to access the login and registration forms.

End Messages: Confirmation messages for successful loading or indicators of potential loading issues.

**2. Registration Page:**

Item Name: Registration Page

Purpose Description: Users (Employer or Freelancer) will input their data (Name, number, email, etc.) and register through the form. Upon submitting the form, the page should send the data to the backend and register it in the database within a maximum of one second.

Source of Input or Destination of Output: User-entered registration data.

Valid Range, Accuracy, and/or Tolerance: Data transmission and database registration should occur within a maximum of one second.

Units of Measure: Seconds.

Timing: The data submission and registration process should be completed within one second.

Relationships to Other Inputs/Outputs: Interaction with the backend to process and store registration data.

Screen Formats/Organization: User-friendly design with input fields for required registration information.

Window Formats/Organization: Single window for the registration form.

Data Formats: Structured format for transmitting user registration details to the backend.

Command Formats: Submission button to send registration data.

End Messages: Confirmation messages for successful registration or indicators of potential issues during the process.

**3. Login Page:**

Item Name: Login Page

Purpose Description: The user must enter their email and password. Subsequently, the front end will send a request to the back end, which will check if the user is registered and, if so, initiate the login session. If not, an error message will be sent.

Source of Input or Destination of Output: User-entered email and password.

Valid Range, Accuracy, and/or Tolerance: The login process should occur seamlessly with accurate validation.

Units of Measure: N/A.

Timing: The login process should be prompt, without unnecessary delays.

Relationships to Other Inputs/Outputs: Interaction between the front end and back end to verify user registration and initiate login.

Screen Formats/Organization: Clear and concise design with input fields for email and password.

Window Formats/Organization: Single window for the login interface.

Data Formats: Structured data transmission for user authentication.

Command Formats: Submission button to send login credentials.

End Messages: Confirmation messages for successful login or error messages if login fails.

**4.  Logged-in Session Page:**

Item Name: Logged-in Session Page

Purpose Description: Once the session is initiated, job offers aligned with the freelancer's interests will be loaded. If the user is an employer, profiles of freelancers matching the employer's interests will be displayed.

***

Source of Input or Destination of Output: User session data, job offers, and freelancer profiles.

Valid Range, Accuracy, and/or Tolerance: Data loading should occur promptly with accurate alignment to user interests.

Units of Measure: N/A.

Timing: The page should load relevant job offers or freelancer profiles promptly upon session initiation.

Relationships to Other Inputs/Outputs: Interaction with the backend to fetch and display personalized job offers or freelancer profiles.

Screen Formats/Organization: Well-organized design with sections for job offers or freelancer profiles.

Window Formats/Organization: Single window for the logged-in session interface.

Data Formats: Structured data presentation for job offers and freelancer profiles.

Command Formats: N/A.

End Messages: Continuous display of relevant job offers or freelancer profiles during the logged-in session.

**5. Portfolio Registration Page:**

Item Name: Portfolio Registration Page

Purpose Description: For freelancers, there will be a section to upload their portfolio, provide a brief description of themselves, upload a photo, and include links to their LinkedIn or GitHub profiles.

Source of Input or Destination of Output: Freelancer-entered portfolio data.

Valid Range, Accuracy, and/or Tolerance: The portfolio registration process should handle data accurately and allow a reasonable range for portfolio content.

Units of Measure: N/A.

Timing: The page should facilitate seamless input of portfolio details.

Relationships to Other Inputs/Outputs: Interaction with the backend to store and retrieve freelancer portfolio information.

Screen Formats/Organization: Clearly defined sections for portfolio upload, personal description, photo upload, and link input.

Window Formats/Organization: Single window for the portfolio registration interface.

Data Formats: Structured data storage for freelancer portfolios.

Command Formats: Submission button to send portfolio registration data.

End Messages: Confirmation messages for successful portfolio registration or indicators of potential issues during the process.

**6. Integrated Chat:**

Item Name: Integrated Chat

Purpose Description: The integrated chat feature will be available exclusively for employers, providing an easy means for them to communicate with freelancers of interest.

Source of Input or Destination of Output: User-entered chat messages, specifically for employers.

Valid Range, Accuracy, and/or Tolerance: Real-time or near-real-time communication with acceptable latency.

Units of Measure: N/A.

Timing: Messages should be sent and received promptly, ensuring a seamless communication experience.

Relationships to Other Inputs/Outputs: Interaction with the backend to facilitate real-time messaging between employers and freelancers.

Screen Formats/Organization: Clearly defined chat interface within the application, accessible for employers.

Window Formats/Organization: Single window for the integrated chat interface.

Data Formats: Structured data transmission for chat messages between employers and freelancers.

Command Formats: User-friendly options for sending and receiving chat messages.

End Messages: Confirmation messages for successful message transmission or indicators of potential issues during the communication process.

**3.2. Functions**

Link to the functional description: https://github.com/orgs/Magneto-Freelance/projects/2

**3.3 Usability Requirements**

1. The system must be fast and properly optimized.

2. The system must be similar to our inspiration, Magneto.

3. The system must have an instructional and user-friendly interface for everyone.

4. The system must feature two-factor authentication to enhance reliability and security.

5. The system must facilitate effective communication between freelancers and employers, aiming to improve hiring times.

**3.4  Performance requirements**


1. Each interface must load within a maximum of two seconds.
2. Each submitted registration form must be stored in the database within a maximum of one second.
3. Each login form must be queried and read within a maximum of one second.
4. Every time a profile is updated, it must be updated in the database within a maximum of two seconds.
5. When a user sends a message to another through the chat, this message must be delivered to the recipient within a maximum of one second.


**3.5  Logical database requirements**

1. Registration Form:

a) Type of Information Used: User data (name, password, phone number, email, occupation).

b) Frequency of Use: These data will be accessed frequently.

c) Confidential Information: Accessible only to developers.

d) All Users Will Have Log-In: All users will be required to have a login.

e) Database Access: Only the backend will have access to the database with this information.

f) Data Retention: All data must remain in the database indefinitely.

2.  Login Form:

a) For this form, email and password will be requested.

b) These data will be queried each time the user logs in.

c) Only the backend will have access to these data.

d) All users will need to provide these data to log in.

e) Two-factor authentication will be implemented to enhance account security.

f) These data must be retained indefinitely.

3. Freelancer Portfolio:
a) The freelancer's portfolio, their descriptions, and social media links will be saved.

b) The data will be used each time someone accesses the user's profile.

c) All users within the platform will have access to this information.

d) Only freelancers will have portfolios within the site.

e) It will be verified that each freelancer's portfolio contains genuine works and is not fraudulent.

f) These data must be retained indefinitely.

4. Job Vacancies:

a) The data used will include the type of vacancy and application requirements.

b) These data will be used consistently within the site.

c) All users will have access to them.

d) Only employers will be able to post job vacancies.

e) N/A.

f) Job vacancies will remain active until an employer removes them.

5. Integrated chat.
a) Mensagges.

**3.6 Design constraints**

The only constraint regarding the process is that it must always be kept in mind that the product must be physically identical to Magneto. This is to enhance the user experience and make it clear that the project is an extension of Magneto.



_**4. Video**_

Link: https://youtu.be/FJDjYj05W40?si=IwS6H-c_yv70ctOP

5.  Project management

Weekly team meetings will be held to analyze progress and update the Kanban board.




