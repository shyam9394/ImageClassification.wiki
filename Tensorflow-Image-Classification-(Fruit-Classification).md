# Tensorflow Image Classification (Fruit Classification)


## Overview
This is a Deep Neural Network that classifies 20 different kinds of fruit by using Keras and Tensorflow. 

The following are the different kinds of fruit that are classified by this Neural Network.
1. Apple
1. Avocado
1. Banana
1. Cherry
1. Dates
1. Guava
1. Kiwi
1. Lemon
1. Lychee
1. Mango
1. Mulberry
1. Orange
1. Papaya
1. Pear
1. Pineapple
1. Plum
1. Pomegranate
1. Raspberry
1. Strawberry
1. Walnut

## Convolutional Neural Network (CNN)
Convolutional Neural Network is a branch of Machine Learning,  most commonly used to analyze and predict visual imagery. 
There are several layers in CNN that include Convolution layer, Pooling layer, Flatten layer, Fully Connected layer. The fully connected layer classifies the fruit.

![](https://cdn-images-1.medium.com/max/1000/1*NQQiyYqJJj4PSYAeWvxutg.png)


## Implementation

### Importing necessary libraries
The keras library needs to be installed in order to import classes from it.

`from keras.models import Sequential`

Sequential class is used to initialize the Convolution Neural Network.

`from keras.layers import Convolution2D`

Convolution2D class creates Convolutional Layers from the images

`from keras.layers import MaxPooling2D`

MaxPooling 2D class creates pools from the Convolution Layer

`from keras.layers import Flatten`

The Flatten class flattens the pooled values into a single vector, that serves as input for the Neural Network.

`from keras.layers import Dense`

Dense function creates a fully connected Neural Network.

`from keras.preprocessing.image import ImageDataGenerator`

The ImageDataGenrator class from keras.preprocessing.image library performs several operations on images.

`from keras.preprocessing import image as img`

This class is used for testing the classification on a new image.


