![Learnings](https://github.com/jpalmerr/ajak-final-project/blob/master/public/image_processing_learning.jpg)

We ran into a problem we had underestimated, due to inexperience, that we had to solve. We needed to convert our dataset into a format our machine could read and interpret. We set this up in our `conv.py` file using a variety of techniques.

**Sequential**

A Keras library tool to convert our pictures into a 2D from.

**CONV2D**

Using convolutional kernal grid to convert intensify the features.

**Max Pooling**

Applying a 2x2 pool to our grid to reduce from *28x28*. It works to keep the important details (pixels) from each area of the grid. 

**Dropout**

Drop out is a technique used to prevent overfitting. The idea is to essentially forget a given proportion of neural networks, so that the machine doesn't begin to learn training data patterns as a way to 'cheat'. 

**Dense**

Applies an *m* dimensional matrix to our grid, reducing the scope for error. A simple example:

| Colour        | Red        |  Green |
| ------------- |-------------|-------------|
| -   | 1 | 0 |

=> Red.

The idea is we are only checking whether our sample *is* or *isn't* the label we're checking against, rather than to specifically tell us which label it is.

**Flatten**

Method to *flatten* our grid into a 1xX vector allowing our machine to process the grid.