# Full stack MVP completed (from user input to model prediction)

## Output 
Our model can now predict a canvas drawing made by user (with clicking and holding mouse). 

## Summary
- Today can be described as a 'breakthrough day', because we have accomplished many tasks which were crucial to the app. We made various decisions which pushed ahead significantly in development process. These breakthroughs are as follows:

### Choice of feature testing:
- Originally we had 2 options to connect front end (canvas) with backend, 1) using a flask api and vue js which interacts with the api with json data. 2) using flask only and use a 'normal' html post request to communicate with server. The issue with option 2 was originally that we didn't find a way to feature test the app, for example with capybara. However, after spending 1 hour on the 'Splinter' framework, we managed to make a sample test on the sample app, and knowing that feature test is feasible, we decided to go for the 2nd option. This is also due to the fact that there is only until Wednesday evening to finish the app and the 2nd option is simpler.

### Using Fabric.js to implement canvas
- Originally our canvas was a long list of code that didn't work. Hence, we went about looking for an existing library, and found one which was called Fabric. Initially we just tried to install by npm, but that didn't work across all machines of the team. And then we found a CDN link for it, which much simplified things. Hence, we implemented the CDN and it draws a canvas without much code! This was a breakthrough because otherwise we had to manually type out a lot of code just to draw a canvas. Using Fabric.js saved us much time and propelled us to move on to the more important part- connecting with backend. 

### Connecting with backend with AJAX post call to '/predict'
- This looked simple as its just an AJAX call, however, we were met with difficulty as nothing would respond from the server after we implemented a return for the post request. This was due to the fact that we didn't clear cache in browser after changes to main.py file, which made the server not returning anything. 

On the server side we implemented the following to make a prediction on the data received: 
- Defined a variable for the data received
- 'Converted image with base64 and output a output.png file. 
- 'Open' the image with PIL
- Put the image on a blank white image (to make background white)
- Initiate a drawing with the new image (with white background)
- Use existing method 'reshape'
- Initiate a prediction object with the reshaped drawing.
- call the function predict(which loads our model, and makes prediction on the drawing attribute of the prediction object)
- The route would then return the predict function

## General learning reflection: 
- The model doesn't yet predict very accruately, and this may be due to the fact that our images are a bit different to the training data in google quick draw.
- It was great to decide on something big early on (the choice of using or not using vue.js) so that we could get the other parts(image processing, etc) working quickly.
- It was much better to use a library than having to write out many lines of code for the canvas and this saved a huge amount of time. 
- Some small errors such as not clearing cache might have taken a long time if it was worked individually (to trying to find where the error is), and it was good to have group approach so that we move through the bottlenecks quickly.