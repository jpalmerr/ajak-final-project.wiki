**Framing: Key ML Terminology**
**Source: Google, 2019 **
**URL: https://developers.google.com/machine-learning/crash-course/framing/ml-terminology**
**Accessed: 14th May 2019, 08:30 BST**

**What is (supervised) machine learning?**

- ML systems learn how to combine input to produce useful predictions on never-before-seen data.

**Labels**
A label is the thing we're predicting—the y variable in simple linear regression. The label could be the future price of wheat, the kind of animal shown in a picture, the meaning of an audio clip, or just about anything.

**Features**
A feature is an input variable—the x variable in simple linear regression. A simple machine learning project might use a single feature, while a more sophisticated machine learning project could use millions of features.

**Break dataset down to:**
- labeled examples
- unlabeled examples

- A labeled example includes both feature(s) and the label. 
- Use labeled examples to train the model.

- An unlabeled example contains features but not the label. 

**Use trained model to predict the label on unlabeled examples:**
- Once we've trained our model with labeled examples, we use that model to predict the label on unlabeled examples.

**Models**
- A model defines the relationship between features and label. 
- Training means creating or learning the model. That is, you show the model labeled examples and enable the model to gradually learn the relationships between features and label.

- Inference means applying the trained model to unlabeled examples. That is, you use the trained model to make useful predictions (y').

**Regression vs. classification**
- A **regression model** predicts continuous values. For example, regression models make predictions that answer questions like the following:

What is the value of a house in California?

What is the probability that a user will click on this ad?

- A **classification model **predicts discrete values. For example, classification models make predictions that answer questions like the following:

Is a given email message spam or not spam?

Is this an image of a dog, a cat, or a hamster?

**Framing: Key ML Terminology**
**Source: Google, 2019 **
**URL: https://developers.google.com/machine-learning/crash-course/framing/ml-terminology**
**Accessed: 14th May 2019, 08:30 BST**

