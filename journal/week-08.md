What image material and categories did I work with?
I worked with woodcut jpgs for training data. There were three main categories in the training data: crucifixion, annunciation, and nativity. 

What transformations occurred between historical object and model input?
The historical objects provided the basis for the training data. The model input simply referenced the training data to calculate which class it might be related to.

What did the confusion matrix make visible?
The confusion matrix made the ratio of expected to predicted classes much more visible. The confusion matrix can give insight into what the model is struggling with deciphering.

Which false positive or false negative was most informative, and why?
The false negatives that occurred with annunciation and nativity occurred the most. One instance of this occurred in annunciation_test_009.jpg of test_id B001. I believe this may have occurred because there was less 
distinction between the two classes as compared to crucifixion.

How did I deliberately break the model?
Adding an image that belonged to an outside class deliberately broke the model because it couldn't label the image as unknown. Therefore, it guessed the class it fit closest to.

What does the model appear to have learned, and what evidence supports that inference?
The model has appeared to learn the common patterns that appear between the three types of images. The images with the most obvious patterns often were sorted with more certainty than the ones that have less obvious 
patterns.

What can the result not establish historically?
The result cannot establish the true meaning behind the imagery. Also, it doesn’t define what time period the image is supposed to be referencing.

Could image classification contribute to my final project?
Most likely, I haven’t decided on my final project as of yet, but soon I plan to decide on what I would like to work with. If my final project has a large number of photos related to it, image classification would 
play a large role in making my project accurate and more efficient.

How could the model or its evaluation be improved?
Having a somewhat larger dataset to train the model on could improve the accuracy of the predictions. However, if the size becomes too large, it could become hyper-specific and lower the reliability of the model.
