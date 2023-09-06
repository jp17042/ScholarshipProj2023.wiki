# Week 1 - Holidays
* I created a lucid chart diagram on how my program will run for each component of the website interface

<img width="901" alt="Screen Shot 2023-04-16 at 10 45 50 am" src="https://user-images.githubusercontent.com/103467624/232260262-c2cf8d13-e2c5-4b15-80e7-0d1cafba27ee.png">

* I started getting html templates and linking them to the websites, instead of manually adding html code into the python code. I had to create a templates folder thst would contain all the html files as django seaches the folder for any template folders the uses those html file contained in there

* I then created a basic navbar that has some item links to the left(logo), middle(weblinks), right(signup/login), and did some basic css. I ahd to link the css in a static folder then had to not some python code imbedded into the html file to allow the link between the css and html files

<img width="1308" alt="Screen Shot 2023-04-18 at 12 10 08 pm" src="https://user-images.githubusercontent.com/103467624/232651917-6dc853f1-506c-436f-8e09-bd39aecf1863.png">

***

# Week 2 - Term 2 (1st May - 7th May)
* I created a new app repository for my signup webpage, this included me using this command "python3 manage.py startapp singup". I then had to link this repository app to the urls in the project files aswell create an urls file in the new app repository. I then had to create a templates folders to link my signup.html files to the app.

* I had an error saying the signup.html file couldnt be found, and I realised I needed to register the app in the settings.py on the project folder as an app. This fixed the error

***

# Week 3 - Term 2 ()
* I created a signup page that rectrieved the data inputed in the html form and It tranfered to the django backend then processed it through the database and stored it

***

# Week 4 - Term 2 ()

* I started created a login page and everything was going fine to start with. I used authenticate() module form a django plugin to authenticate the data that was retrieved from the html login form, but it wasnt doing what I wanted. It wasent going to the homepage when login is successful and instead reloaded the page. This meant it wasnt authentication properly.

* I did some research and saw you can use debugging techniques to figure out the problem: print(user) which printed what was being authenticated to see if the django backend was reetrieving the correct data.

* I figured out that some of the code was missing an indent so I fixed that then these errors popped up: <img width="1419" alt="Screen Shot 2023-0
<img width="1419" alt="Screen Shot 2023-05-14 at 2 46 39 pm" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/d30406b3-5c49-4367-81dd-eb50d8f90a46">
5-14 at 2 46 39 pm" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/4af4dc84-bb9f-4853-a93f-26e5408231d5">

* I found that I had used the email as the authenticated input when really it is suppose to be username, after this error was fixed it was displaying that data was not found in the database. I thought this was strange so I inputed this line inso the console to see if there was actually that username in the data base: <> -> It came back false

* I did some research and found out that by default django was saving the data to another model that was defualt and not my model that I created
* I decided to manual put in data to the default model and the login worked perfectly

***

# Week 5 -  Term 2

* Now I figured out the problem I needed to recode the signup page. 
<img width="634" alt="Screen Shot 2023-05-16 at 11 49 47 am" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/8abf615c-6ad8-44d0-a496-9f8167909521">

*The main thing I needed to change was this line which imported the user data to the default model auth_user: 
<img width="546" alt="Screen Shot 2023-05-16 at 11 50 35 am" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/056380be-648c-4198-89c3-045d6164c7a4">

* I made a logout function that when logged in the signup and logout would be hidden and logout would be visible

# Week 6 - Term 2

* Now that all the login/signup/logout functions were working, I came to the problem where I needed to create a sperate area where only the user login can access it and each user on the database has a sperate one. I viewed many websites trying to figure out of to over come this obsticale. I thoguh mabye anytime someone signs up a seperate database is made. I did some research and found a line of code that creates a database by importing the module os and using this function: 
<img width="1021" alt="Screen Shot 2023-05-23 at 11 23 52 am" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/1a77c379-5da2-4bfe-b410-9080923479cd">

*The obly problem with this is that I would have to use <> to change the route of the database which was very incovineint and took up to much storage. I contacted my uncle who is a software developer over in aussie, and he suggested instead of making a database for each user, mabye create a new table for each user within the database. This was a really good idea as It allowed for my data to be structered and made it more secure as data wasnt across multiple databases:

<img width="733" alt="Screen Shot 2023-05-23 at 11 28 45 am" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/19bb6e52-ebdd-4d24-823f-0c8b1f3be907">

* Above is the process in which create a seperate table within the database for each user. I used paramenters to have a different name for each table which included the ID associater with the user.

# Week 7 - Term 2

*I was getting an error that the data for the actual question wasnt being saved to the database. After analysing the code I found I needed to change the code from this <img width="496" alt="Screenshot 2023-06-08 at 10 37 18 AM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/26b9a4dd-77b9-45e9-be4a-38df36ad6744">
to this
<img width="585" alt="Screenshot 2023-06-08 at 10 37 10 AM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/78bebbc2-247f-4624-a8fd-d9287949aa3f">

* I then wanted to edit the code so the pop up box would open up exactley aligned to the search bar no matter how big or small the screen was. I used this code to dynamically adjust where the pop up box is positioned. I tried many different solutions but this one worked the best for me.

<img width="532" alt="Screenshot 2023-06-16 at 9 13 02 AM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/02000264-2b9a-41c0-89c4-75d9daa6ea9e">

* I now wanted to allow for a user to search the data in the database using the search bar that I had implemented into the survey page. I firstly search up how to do this and found that you can use javascript to send XMLHttp requests from the database to the html page. This code below shows how it is done: 
<img width="550" alt="Screenshot 2023-06-16 at 9 16 16 AM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/172c919e-6bb1-4fd5-b5b3-daf764158f94">

* The first function get the XLM request and stores it into a xhr variable. It then defines the url and parses datase with responseTest, then that data is then used as a parameter for the second function which displays the results.
* I was getting an error where is wasnt parsing the html data properly. I figured out I wasnt calling the 2nd function in javascript and instead it was calling the whole html template not the parse request data. To fix this once the data was parsed I called the second function, and this fixed it. 

<img width="444" alt="Screenshot 2023-06-13 at 9 30 04 AM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/87e477e1-201a-461d-b8c1-ac07918d51a4">

# Week 8

* The data that is search is being succesfully displayed but I am getting an error where when the search data is displayed the search bar is pushed up. After debugging and trying different solutions, I found I needed to add this code into the css which made the results have a bigger margin, which removed the bug of the search bar moving up when results are displayed.
<img width="124" alt="Screenshot 2023-06-21 at 1 27 47 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/4385cedc-e028-415f-861b-d8ed4451d2f4">

* I was talking to a fellow student and he suggested I use data tables to display the data as it has bilt in bootstrap and css that allows you to search organsize and display the data all in a few lines of codde. I thought this is sutable and would allow me to search for data and not have to press enter to display data. It would also allow me to see the data is a more organsied structure

* While implementing the datatables I was getting this error below:
<img width="1214" alt="Screenshot 2023-06-26 at 2 40 07 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/49dd147e-fd14-433e-8ded-aa842c4cde97">
I figured out that the [0] wasnt being excecuted properly and afetr doing some research founf I can replace [0] with .0 which allowed to get the specific data in the dict/array.
*Bellow is what the survey page looks like now:
<img width="1726" alt="Screenshot 2023-06-27 at 11 18 46 AM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/959588bc-8216-4892-b2f8-5bdfdaa3da3f">

# Week 9

* I had a break this weeke to focus on other internals

# Week 10

# Term 3

# Week 1

* I got some feedback from my clients and they said I should make a login for companies and a seperate login for users wanting to fifull a survey. To do this I would need when logging in a page before where users can choose between company signup and clientele.

* I added another input to the signup page where users can input wether they are a user or using it for a business. I ran into a problem, because i am using Django build in model to save data, I cannot add a table to it. I this error message - 

<img width="1260" alt="Screenshot 2023-08-07 at 2 17 59 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/91a9d9dd-d883-4cc5-8461-6e55fcb40f29">

* To fix this I am going to use one of the pre built collums in djangos auth users table, which is First name, cause this made most sense.
* I did all of the neccisary changes with these changes -
<img width="675" alt="Screenshot 2023-08-15 at 4 36 31 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/bba02cf7-4f44-4cd2-914a-342c436c78c9">
<img width="297" alt="Screenshot 2023-08-15 at 4 36 35 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/6348c167-8996-407a-af5c-e7c309d392c6">
<img width="327" alt="Screenshot 2023-08-15 at 4 36 40 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/a4ef4781-5532-45b7-ab8b-4506a78a716c">

# Week 2
* Now I needed to have 2 seperate pages when a person logs in under a company or a user. To do this I figured out I can do a similar line of code to this 
<img width="190" alt="Screenshot 2023-08-16 at 7 46 06 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/c448570e-2d02-44c0-9c0e-1c03ffb89736"> 
and instead put this line of code 
<img width="220" alt="Screenshot 2023-08-16 at 7 47 17 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/7d97d490-9990-4c25-8ccf-dfc9ee06a13f">
What this basically did is if the user.last_name data in the database is company, only users that are a company last name would have access to the add survey page.

# Week 3
* I messaged my stakeholder of my project, and He said that he meant that there are 2 seperate users, with the users instead of having a login  to make it fast and easy for users to fill out the surveys, message is shown below.

* I decided the best way to have a database of emails where the surveys will be sent out to, is where users can upload a csv file of emails and that will be uploaded to the database. 

* To start with I need to have another link in the nav bar. To do this I created a link next to the logout, so only logged in users can access the account section link in the nav bar - bellow is the an image of it 
<img width="1727" alt="Screenshot 2023-08-22 at 12 14 56 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/a89949e3-2277-4b0d-a777-2c5787c92e99">
with this code
<img width="320" alt="Screenshot 2023-08-22 at 12 23 11 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/ff104249-1af6-4374-93ac-99b1e706bc04">

# Week 4

* I was getting this error where the new app would give this error, stating the template couldnt be found - 
<img width="1728" alt="Screenshot 2023-08-24 at 12 05 19 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/f80efd82-d99c-4ed9-9018-20d1df74281f"> - I figured out I needed to change this code here by adding a DIRS but making it empty - 
<img width="500" alt="Screenshot 2023-08-28 at 7 39 22 PM" src="https://github.com/jp17042/ScholarshipProj2023/assets/103467624/1ea2f37f-ef8c-44c5-bd26-4f246c9048be">

* This fixed the problem :)
* I now needed to make a csv input form on the page where a user can upload there csv form and for that data to be processed to the database
* To do this I would





