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
I’ll work through a tutorial on cats vs dogs on CNN to help understand it


## 25th Sep 2023

Present: Andrew Wyllie, Chris McCaig

**Minutes**

-	Spectrograms are my best starting point once I have a complete dataset
-	Spotify policies around AI training and that I could try to contact someone at Spotify but there’s a low chance of them getting back to me and letting me use it
-	To solve my compatibility issues I should set up a new virtual environment
-	I should set up and add to my dissertation as I go so that when I write it up I have less work to do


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

- The data set I found is good to use with the spectrograms with each song, however, I need to read through the data to understand all of it along with finding if the length of all the songs is the same 
- You told me to try using a fully connected neural network with 4 layers and add 2 convolutions after
- Using models RESNET and VGG 16 and how I can use these and 'chop the top off' and specify it for this project
- You explained in more detail how Convolutional Neutral Networks work as well as using dropout to stop overfitting

**What I’ll get done this week**

- Read through the data set and understand what is useable for the ML model
- I will find out the length of all the spectrograms
- I'll do some reading on Neural Networks to help understand the models 
- I'll try using the RESNET model to start working through a binary classification of Classical vs Metal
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
- Having my model and the story of making it work will be a good topic for the diss rather than using a pre-trained model but I should still give it a go


**What I’ll get done this week**

- I'll have the current neural network working on 2 and 10 genres
- I'll have the data saved to an external file
- I'll try using the pre-trained models and compare them to my model steps of 5 epochs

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

- Using matplotlib to show the loss and accuracy from my current model
- I tried adding two layers of convolution to my model and the results were worse so I'm trying one layer now and I'll work up to 20 epochs
Using convolution is much faster on my laptop
- I still have no success with connecting to the Linux servers I tried getting on ssh1 but I couldn't remember my password
- This week has been fairly busy with a group presentation and course work so I haven't made the progress I'd like

**What we discussed**

- The data might be compressed meaning that convolution won't work but I should still run it with multiple genres
- I should look into the F1 scores because training can be misleading in binary classifications
- Using a confusion matrix would be ideal for the dissertation and reporting genres too similar to tell apart 

**What I'll get done this week**

- I'll start using 5 genres instead of 2 and I'll run the current models on the larger dataset
- I'll use the F1 scores as well as loss and accuracy outputs.

##  30th Oct 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I finally got connected to the servers but now I'm having trouble running the model because there isn't pytorch on the server and when I try to set up a virtual environment, I'm told I don't have enough allocated storage
- I got the model working with 5 genres and the 5 fully connected models with no feature extraction are performing better than using convolution
- I started displaying the f1_scores but I haven't finished that yet

**Minutes**

- I can stop the model overfitting by ending the training once loss doesn't decrease by ~0.1
- I could make the fully connected model (with no convolution) deeper by adding a layer after the first one
- I can try converting the images to greyscale/cropping/resizing to increase accuracy
- I can use a 3-way binary classification model to reassure the main model and compare results
This week I'll give up on convolution

**What I’ll get done this week**

- I'll have f-scores outputting with a confusion matrix
- I'll test a 3-way binary classification


##  6th Nov 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- Model now outputs f1-score but is still working on the confusion matrix
- When the loss doesn't change by 0.1, the model stops training to stop overfitting

**What we discussed**

-

**What I'll get done this week**

-


##  13th Nov 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I've been using Colab and have results for comparing 2, 5 and 10 genres 
- I've built the models for the One vs One Classifier but I'm struggling to get an output, I've spent this week mostly doing coursework

**What we discussed**

- One vs One polling and how to choose winners in draws using the results from the model that compares them.
- Having a final product that compares 5 genres well is better than getting to comparing 10 genres
- I should choose genres that have stark contrasts visually to give the model a better chance of high accuracy

**What I'll get done this week**

- I'll try and fix the issue I had with choosing the final result and if I can't I'll go back to 3 genres.
- I'm going to change my data set to use more contrasting spectrograms


##  20th Nov 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What I'll get done this week**

-


##  27th Nov 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**
- I fixed the problem with the five-genre prediction in the OvO classification so now it outputs similar to other
- I'm having a problem with colab in that when I can't connect to the GPU there is enough memory to run the model
- I didn't manage to get the polling working because I was focusing on making sure the outputs of both models were correct as they appeared random

**What we discussed**

- Once the polling is working, that could be the end of the project, but I could also add more 
- I should ideally output the probability of the model predictions and consider false negatives but the threshold for acceptable errors isn't as high as a model used for cancer screening
- I could save time and resources by making the model work with 3 genres

**What I'll get done this week**

- I have two coursework submissions this week so I won't be spending too much time on it, but I want to make a model that compares three genres and get it polling the results of both models and display one matrix

##  4th Dec 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I made a model which compares 3 genres, but I haven't got them compared into one confusion matrix

**What we discussed**

- Using Resnet as a benchmark would be good for the dissertation but because it uses convolution there might be a better model for this specific project
- Stopping the training sooner to reduce diminishing returns on the model

**What I'll get done this week**

- I'm not sure how much time I'll have this week due to revision but I aim to get a pre-trained model working for comparison
- I'll stop the model from training past a loss of 0 and see if that solves the blues problem in the OvO model


##  11th Dec 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- Corrected the function that stops training when loss gets to 0
- I've been trying different types of image augmentation and I have the results to show you

**What we discussed**

- Tips for the status report

**What I'll get done this week**

- Status report


##  18th Dec 2023

N\A

##  25th Dec 2023

N\A

##  1st Jan 2023

N\A

##  8th Jan 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

- The use of a Gantt chart to help lay out the project for semester 2 with hard deadlines set
- I should also look at the accuracy and not only F-score
- Considering baseline accuracy from random chance is 20%. if I can make an argument for 60% that would be fine to aim for
- I could still change genres to more contrasting spectrograms, if I can't tell them apart then a machine probably can't
- Getting full or blank columns in the confusion matrix could be caused by having too many layers, I should drop the layers back and have a steadier decrease in connections
- For the dissertation, I should have a first draft of the background section by mid-February or earlier if possible.
- The quality of the background section depends on the content and the use of appropriate vocabulary for a research paper. 

**What I'll get done this week**

- Gantt chart with overlapping schedules and hard-set deadlines
- Get both models running and comparing results and giving only 1 output
- Have a look at writing the background section and add the layout.


##  15th Jan 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- This week was not as productive as I hoped the machine learning coursework was pushed back over the holidays and I left it until the last week
- I have a completed Gantt chart from week one up to the deadline on the 22nd of March
- I don't have both models comparing results into one confusion matrix, I've been looking at how to extract the probability and I think I've got it now

**What we discussed**

- The Gantt chart looked okay, but I can expect the allocated coding timings to change
- Remember the baseline is 20% for a random chance so currently having 50% isn't bad

**What I'll get done this week**

- Finish combining both models into one confusion matrix
- Look at research papers for the desired accuracy to stop improving at
- Chose better genres to make my job easier


##  22th Jan 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I selected Blues, Classical, Hip-hop, Metal and Pop and updated the data on colab and I already saw improvements.
- I have the certainty of predictions but I still haven't got them into one confusion matrix
- After looking at a few research papers, they agree around 80% is considered a success, so I want to aim for a 60% accuracy minimum

**What we discussed**

- When comparing the two models I can use limits of uncertainty to void certain results for example if the five-genre comparison is 95% sure of its prediction I could not worry about comparing it to the OvO classification.
- The quality of my code is more for myself than my marker

**What I'll get done this week**

- Finally finish comparing the results of five genres and OvO classifiers
- Get the models to reach at least 60% but ideally 80%, I'll try adjusting variables and record results.


##  29th Jan 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- Both models are finally comparing properly, but the predictions are terrible I'm not sure if more processing power would help
- I have the five-genre model getting to ~60% on its own so I think using the binary classification might have been a waste of time.
- I've also tried augmenting the images before sending them into the network, I had cropped it before, but it wasn't working as well as it could have
- I'm now running a few experiments on testing the number of layers and using drop out.

**What we discussed**

- For the dissertation, I should aim for a minimum of over a page of references 
- The qualitative evaluation I proposed isn't suitable for my project because I already have good accurate data, and I should be able to reach the 30-page minimum alright without it.
60% is much better than the baseline 20% and I should focus on writing the background section
- I can look into running my model on Kaggle if I need more processing power
- The background section should start very wide and generalised and lead into being more specialised with specific examples of similar papers

**What I'll get done this week**

- Completed background section, at least the basic structure and references
- Keep tinkering with the five-genre model


##  5th Feb 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I massively underestimated the time this would take - I've spent most of the week reading papers and trying to find a way to lay the background section
- 've ended up with less than a page but I do have a better sense of how it's going to go

**What we discussed**

- The background section should be close to 10 pages
- I should focus on getting content on paper and not aim for a polished final version
- I should separate genre classification and the other ways people have tried solving it with image classification methods and advancements

**What I'll get done this week**

- a completed background section with references and a few diagrams


##  12th Feb 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- I wrote 4 bad pages then restarted and wrote 5 this weekend.

**What we discussed**

- I should also add how other people have solved this without using spectrograms and any other differences.
- I'm going to aim to have 8 pages minimum by Wednesday.

**What I'll get done this week**

- 8 pages by Wednesday


##  19th Feb 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 7 pages of background section

**What we discussed**

- You're going to try and read the background section and give me feedback before our next meeting
- The background, implementation and results section will be the bulk of the project

**What I'll get done this week**

- Completed Implementation section


##  26th Feb 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What I'll get done this week**

-


##  4th March 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What I'll get done this week**

-


##  11th March 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What I'll get done this week**

-


##  18th March 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What I'll get done this week**

-


##  25th March 2023

Present: Andrew Wyllie, Chris McCaig

**Work Accomplished**

- 

**What we discussed**

-

**What I'll get done this week**

-