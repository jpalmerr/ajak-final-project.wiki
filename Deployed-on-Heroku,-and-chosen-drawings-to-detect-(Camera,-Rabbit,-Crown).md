## Output
- Deployed on Heroku at http://ajak-doodler.herokuapp.com.
- Filtered, chosen, and implemented the images to draw on the app, (Camera, Rabbit, Crown)

## Deployment
This morning we paired to deploy the app on Heroku. This seemed easy at first, however, we were met with some challenges. The first problem was that we tried to deploy the app just with flask, and not an additional server (e.g. gunicorn). This proved difficult as there weren't many documentation online on using just the flask app and most were using Gunicorn. Hence, after some discussion, we decided to add Gunicorn into the app. This was beneficial as we followed many tutorials and it was relatively straightforward. 

However, we didn't add the Guicorn to requirement.txt, which would install the dependencies. This created an error in Heroku where it didn't recognize any web processes running. We took a bit of time to fix this by researching this error online and it worked after inputting the line into requirement.txt.

## Implementing drawing categories to the app (ie. user to draw Camera, Rabbit, Crown)
After training and implementing circles, triangle, and square, we wanted more of a challenge, and fun. Hence, we experimented with many different shapes on google quickdraw (such as effiel tower, animals, and other objects). While initially having the idea of implementing animals, we found that some of them in the category were rather difficult to draw. 

Our model also were having difficulty detecting similar objects, hence we chose camera, rabbit, and crown, which are all very distinguishable with each other. This was a good because our model then predicted the shapes more accurately, (provided that the user draws a decent shape). 

The process to choose the images was:
- download the google quickdraw npy data for that category (e.g. cat)
- load the new data in load_data.py, which will generate items & labels, as well as x_train, x_test, y_train, y_test(which are the training and test data)
- use train.py to train the model
- load the new model into the predict method in prediction.py
- run the app and see the prediction result 


Some other modifications we did 
- reformatted the image server-end so that it has a white background (same as google quickdraw images)
- refactored the constants in our model to another file called constants.py
- refactored the loading of data from train.py to another file called load_data.py


## General learning reflection
- It can seem very easy to set up something like Heroku deployment (if one is proficient, it could technically be done in 10 minutes), however if the configuration (and in this case, the requirement.txt file which installs Gunicorn) is not set up right, it can take a while to figure out. Plan carefully and think laterally when problems such as 'no web processes found' appear.
- Choice of shapes is often by try and error, and as a beginner into the field, its a good idea to choose simple, but distinct shapes. 
- You can not easily make the user input to be exactly the same as google quick draw data, we did a formatting by making the background white, but maybe there are other things one could do to increase the similarity and hence the accuracy.