Welcome to the living to do list! Since we are not allowed to use issues in a fork, we maintain a list in the wiki.

# Deployment
The application is now running on both http and https! 

`In the original server application there is a JWT secret key as well as a 'normal' secret key. Are these requirement? And if so should I use the same or a new secret key?`

# Data-collection
Heroku: [onderzoek-nemo.herokuapp.com](https://onderzoek-nemo.herokuapp.com)
- Increase size of images within the IAT
- Add a sound-button with a linked audio file to each page with text
  * _Done for now_: Update of images and video (and how do I put everything in the database? - script.py)
  * _Done_: Add counterbalanced IAT's
- _Working on_: Previous programming experience: two MultipleChoiceSpecial questions should be added before the video plays
  * _Done_: Remove the open question from json file 'wat doet een programmeur'
- _Working on_: Change the likert scale from 7-point to 5-point including new labels (which differ per question)
- Change the demographic question ('achtergrond') to two side-by-side questions about the background of the parents

# Demonstration
Heroku: [onderzoek-demo.herokuapp.com](https://onderzoek-demo.herokuapp.com)

I would like to have a demonstration IAT with fruit and vegetables (fruit en groente), this application does not need to store anything and the same eight images can be repeated over and over again. The application should look the same as the IAT questions in the data-collection app. I tried some stuff in data-demo, but everything can be overwritten.
- I did create a demo.json and added fruit/vegetable to api/script.py with some placeholder images.

# Participate from home/on own device
Heroku: [onderzoek.herokuapp.com](https://onderzoek.herokuapp.com)
Not started with this yet, and above have higher priority. We would like to be able to hand out a link so that people can participate on their own device/at home. 
- Landing page where you can start one of the following apps
- Children at home  For this the application can be the same as data-collection in the random version. The only thing that needs to change is that the informed consent should be the first page of the collection app (so no separate tab or queueing system)
- Parents at home For this the application can be almost the same as the children at home, only difference are textual changes (which is something I can do myself) 
- Parents at the museum This is the most tricky one, this should be the same as the at home version (consent in the collection phase) but the handling of the IAT should be as programmed for the dissemination app
- Informative  This application can be the exact same thing as the children at home application, but does not include a informed consent and does not save any data

# Data analysis
- Shirley: double check if all needed data is in the database
- Shirley: check how version is saved in database