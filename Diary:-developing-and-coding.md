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
``from django.shortcuts import render, redirect
from django.contrib.auth.models import User
from .forms import SignupForm
def signup(request):
   if request.method == 'POST':
        form = SignupForm(request.POST)
        if form.is_valid():
            print('hi')
            username = form.cleaned_data['username']
            password = form.cleaned_data['password']
            email = form.cleaned_data['email']
            User.objects.create_user(username=username, password=password, email=email)
            return redirect('/')
        else:
            print(form.errors)
   else:
       form = SignupForm()
   return render(request, 'signup/signup.html', {'form': form})``

