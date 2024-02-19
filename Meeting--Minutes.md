# Meeting Minutes

## 20th Sep 2023

Present: Andrew Wyllie, Chris McCaig

**Minutes**

The importance of finding a good data set 
-	To find similar cases and what data they used
-	Find what information can be pulled from Spotify APIs

Ways to differ music genres 
-	Beats per Minute
-	Using a Spectrogram (taking a 20s-30s segment)
-	Length of Song
-	Try a test run on opposing genres

Possible focuses of Genre
-	Could focus on top-level main genres
-	Could dive into one genre and explore sub-genres within

The presentation of the tool could be a web app or runnable from the command line

**What I’ll get done this week**
I’ll find a good data set to use 
I’ll find out if Spotify have any useful APIs regarding genre
I’ll find tools to get the spectrograms of songs
I’ll work through a tutorial on cats vs dogs CNN to help understand it


## 25th Sep 2023

Present: Andrew Wyllie, Chris McCaig

**Minutes**

-	Spectrograms are my best starting point once I have a complete dataset
-	Spotify policies around AI training and that I could try to contact someone at Spotify but there’s a low chance of them getting back to me and letting me use it
-	To solve my compatibility issues I should set up a new virtual environment
-	I should set-up and add to my dissertation as I go so that when I write it up I have less work to do


**What I’ll get done this week**
-	Contact someone at Spotify to ask for access to their dataset
-	Remake my virtual environment so I can run the cats and dogs tutorial
-	Set up the dissertation so I can add to it when I need to

## 2nd Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I found a very detailed dataset on Kaggle with matching spectrograms so I didn’t try contacting anyone at Spotify
- I set up another virtual environment using PyTorch instead of TesnorFlow
- I also followed and completed the cats vs. dogs tutorial

**Minutes**

- The data set I found is good to use with the spectrograms with each song, however I need to read through the data to understand all of it along with finding if the length of all the songs is all the same 
- You told me to try using a fully connected neural network with 4 layers and add 2 convolutions after
- Using models RESNET and VGG 16 and how i can use these and 'chop the top off' and specify it for this project
- You explained in more detail how Convolutional Neutral Networks work as well as using dropout to stop overfitting

**What I’ll get done this week**

- Read through the data set and have understood what is useable for the ML model
- I will find out the length of all the spectrograms
- I'll do some reading on Neural Networks to help understand the models 
- I'll try using the RESNET model to start on working through a binary classification of Classical vs Metal
- I also want to make sure my Github is set up properly so I can add to the dissertation from now

## 9th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- ...........................................

**Minutes**

- Predictions becoming the same isn't caused by overfitting I could try a higher number of epochs
- You said I can use the stlinux servers to find out which have GPUs
- I could try another 2 genres as metal and classical might have similar spectrograms
- I should try running the model in steps of 5 epochs and save the predictions and weights in a file to find the best
- Once I have a working model I should change the output from 2 to 10 and try on all genres
- Having my own model and the story of making it work will be a good topic for the diss rather than using a pre-trained model but i should still give it a go


**What I’ll get done this week**

- I'll have the current neural network working on 2 and 10 genres
- I'll have the data saved to an external file
- I'll try using the pre-trained models and compare to my model steps of 5 epochs

## 16th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I've set up a results file to start comparing Epochs of models and different layers
- I tried running my current model up to 20 but my laptop is struggling 
- I couldn't figure out how to connect to the stlinux servers but I think that will help with the volume of work

**Minutes**

- The data might be compressed meaning that convolution won't work but I should still run it with multiple genres
- I should look into the F1 scores because training can be misleading in binary classifications
- Using a confusion matrix would be ideal for the dissertation and reporting genres too similar to tell apart 

**What I’ll get done this week**

- I'll start using 5 genres instead of 2 and I'll run the current models on the larger dataset
- I'll use the F1 scores as well as loss and accuracy outputs.

##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-

##  30th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**Minutes**

- I can stop the model overfitting by ending the training once loss doesn't decrease by ~0.1
- I could make the fully connected model (with no convolution) deeper by adding a layer after the first one
- I can try converting the images to greyscale/cropping/resizing to increase accuracy
- I can use a 3-way binary classification model to reassure the main model and compare results
This week I'll give up on convolution

**What I’ll get done this week**

- I'll have f-scores outputting with a confusion matrix
- I'll test a 3-way binary classification


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-


##  23th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What i'll get done this week**

-
