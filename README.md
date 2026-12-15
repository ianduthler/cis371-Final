# Assignment Tracker

This website works to collect the different assignments, quizzes, exams, etc that students typically need to remember into one website.

## How is this any different?

This website also incorporates AI, allowing users to run a script that pulls the necessary information off of BlackBoard to plug into the site.

## How does that work?

The user will run the python script, and need to put in there username/password once:
**export BLACKBOARD_USERNAME='your_username'**
**export BLACKBOARD_PASSWORD='your_password'**

The program will then use a free library called Selenium to access Blackboard, and navigate through the pages to pull assignment info.
After that is done, it will save the information to a file that can then be imported into the website to automatically track assignment detais.
