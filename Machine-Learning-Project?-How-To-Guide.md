**Thinking of setting up your own machine learning project? Here's a how-to guide of the key questions you should be asking to help your thought-process:**

Machine Learning is nested within the whole domain of Artificial Intelligence (AI)...

**1. What is the problem you're trying to solve?**

- Is Machine Learning the right approach for your project?
- Are you trying to work with images? Are you working with numerical data?

**2. Data Acquisition and Understanding the Dataset**

Where are you going to get your dataset from? How big is your dataset? Is it the best dataset for your project? Are there issues with the data?

Delve into your dataset, understand it's structure. What is the format of the data? What features are within the dataset? What parts of the dataset do you want to capture? Which bits are relevant? 

N.B. You may not need all of your dataset - be aware of model biases etc.

**3. Which modelling approach is suitable for the domain you're working in?**

Are you going to let the model learn by itself (unsupervised learning), or are you going to guide the ML training through (supervised learning)? 

Here's a good link to choosing the suitable estimator for your project:

**Machine Learning Map:**
https://scikit-learn.org/stable/tutorial/machine_learning_map/index.html

- Classification,
- Regression,
- Clustering?

**Here's some good documentation on Machine Learning in general:**
https://scikit-learn.org/stable/documentation.html

**4. Data Processing and Formatting**

Ok, data is never in the form you want it to be...there will be some data processing and formatting to get the data in a form that's suitable for your machine learning project.

**5. Machine Learning**

...There are so many options out there. Best to explore for yourself.
Tensorflow and Keras is a good option, as well as Sci-Kit Learn :) There are pros and cons for the technologies you choose. If you want, you can even set up a CoLab notebook (it's like a Jupyter notebook), so you can experiment a bit.

If you want a quick run down on the Machine Learning, checkout the crash course in ML from Google: https://developers.google.com/machine-learning/crash-course/

**6. Data Splitting**

Once you have your dataset ready, a consideration is splitting your dataset into a training and a testing dataset.

The training dataset is the dataset your ML model will train on; your testing dataset is the dataset your ML model will be tested against to check how well the model is performing. 

There are many mathematical approaches to measure model performance; but it is important to be aware of model overfitting - in this case, the model will be overfitting/biased to the training dataset.

It is important also to randomise the dataset, so order doesn't have an impact on the model training process.

The rule of thumb is generally 90% of data training / 10% dataset for testing, but we have also seen 75% / 25% split as well as 80%/ 20% split, so a better approach would be to evaluate accuracy

**7. Model Training**



**8. Model Fitting**



**9. Model Tuning**

**10. 









