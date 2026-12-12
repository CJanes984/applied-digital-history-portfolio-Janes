Part 1: Why would a historian classify images?
Checkpoint 1: Write two or three sentences explaining one historically useful application of image classification and one claim classification alone could not establish.
Image classification can be incredibly useful for organizing a large set of images. Classifying images allows historians to pull images based on specific keywords. If a historian needs images relating to crucifixion, it’s easier to find exactly what they need. However, classifying images can only put them into groups based on the visible details in an image. The true significance or meaning behind the image may be hidden by the simple visible indicators it gives off.

Part 2. Understand the supplied dataset
Checkpoint 2: You have checked the folders and recorded one visible difference among the training images.
The appropriate number of images are in each folder. The main visible difference that is immediately noticeable upon first glance is that the dimensions are much smaller in the challenge folder than in the training folder. This difference in resolution can affect how the image is perceived.

Part 3. Make predictions before training
•	one visual feature that often distinguishes the two scenes - Annunciation images often have a figure shining from the sky and a person holding a staff. Nativity scenes often have a shed and three or more people in them.
•	one kind of image you expect the model to classify easily - I would expect the images that are closely related to the Annunciation to easily be classified.
•	one kind of image you expect the model to find difficult - I would expect lower-resolution, busy scenes to be harder to identify, for example, some of the smaller nativity scene imagery.
Checkpoint 3: You have recorded one expected distinguishing feature, one potentially easy case, and one potentially difficult case.
√

Part 4. Train the first two-class model
√

Part 5. Create the prediction log
√

Part 6. Test model A on withheld images
Workflow tip: Keep Teachable Machine and the prediction log open at the same time. Use Alt+Tab on Windows or Command+Tab on macOS to switch quickly between the two windows as you test each image and record its result. - √
Checkpoint 4: Your prediction log contains one row for every withheld test image, including actual label, prediction, both scores, and observations.
√

Part 7. Add a third scene
Did predictions for the original two scenes change?
Yes, predictions changed after adding the third scene. In some cases, the prediction changed even when the new class was a 0% prediction. For me, this occurred with nativity_test_007.jpg.
Which new confusions appeared?
	Some previous predictions that were correct were now scored incorrectly to the point that they are placed into the wrong prediction class.
Does the third class overlap visually or iconographically with either earlier class?
	There is a small amount of visual overlap. This overlap is the most likely cause of the sorting being off when processing the same photos.
Did an image previously receiving a high score become less certain?
	Yes, as I previously stated, nativity_test_007.jpg became less certain after the new scene was introduced. 
Does adding a class make the task historically more meaningful, or only more difficult?
	Since most classifications stayed relatively accurate, I believe this extra class made a historically meaningful impact.
Checkpoint 5: You have recorded the results for a three-class model and identified at least one way in which adding the class changed the classification problem.
√

Part 8. Test the supplied challenge images
Compare the challenge results with the ordinary test results. Do not combine their accuracy figures: the ordinary test set measures performance on broadly typical unseen images, while the challenge set asks how the model handles less familiar visual forms.
The results differ on certain images, but for the most part they appear quite similar.
Checkpoint 6: All required rows are complete: 20 rows for model A and 45 rows for model B. The 30 optional model C rows may remain blank.
√

Part 9. What is a confusion matrix?
√

Part 10. Use an LLM and Colab to create the confusion matrix
Checkpoint 7: Your notebook displays validated numerical and visual confusion matrices for model A, model B, and the model B challenge results. It reports false positives and false negatives by selected class and lists every error for inspection.
√

Part 11. Test the model beyond woodcuts
•	a painting depicting one of the three trained scenes;
Crucifixion painting test results: 0 Annunciation, 1 Nativity, 99 Crucifixion - Predicted class: Crucifixion
•	a sculpture depicting one of the three trained scenes;
Nativity sculpture test results: 63 Annunciation, 33 Nativity, 4 Crucifixion - Predicted class: Annunciation
•	a photograph depicting or staging one of the three trained scenes.
Nativity photograph test results: 96 Annunciation, 3 Nativity, 1 Crucifixion - Predicted class: Annunciation
Compare the three results. Does the model continue to recognize the scene when line, color, texture, three-dimensional form, setting, and photographic realism differ from the woodcut training images? A correct result is evidence about this particular image, not proof that the model works across the entire medium.
	The model seems to accurately decipher a crucifixion in a different media medium, but struggles to identify nativity scenes.
•	a woodcut outside of the given subjects;
woodcut: Noah’s Ark, predicted class: Annunciation, scores: 99 Annunciation, 1 Nativity, 99 Crucifixion
Checkpoint 8: You have tested a painting, sculpture, photograph, and woodcut outside the trained classes and recorded all four results in your journal notes.
√

Part 12. Why do some images work and others fail?
The first image that surprised me was annunciation_test_003.jpg. The result caught me off guard because upon first glance at the image it appears strikingly obvious what class it belongs to. The expected class was annunciation, but the predicted class was crucifixion. As stated, this caught me off guard because I believed the image to be strikingly obvious, especially given there was no object resembling a cross. The visible features that may explain why the model got this distinction wrong could be that the wings could be misinterpreted as arms covering a cross.
The second image that really surprised me was Noah’s Ark. I hypothesized that the image model would assume it was roughly 1/3 each class, but the results indicated that it believed it belonged to Annunciation. There was no expected class because the image was outside of the given subjects, but the predicted class being Annunciation caught me off guard. The result surprised me because I thought the art direction would’ve indicated a more nativity classification because of the backgrounds. The model may have gotten it incorrect because of the heavy dominance the sky has on the woodcut.
Checkpoint 9: You have discussed two surprising results and proposed a possible explanation for each.
√

Part 14. Write the interpretation
What is the most important argument you would make about the use of image classifiers in historical research?
	Image classifiers are essential tools for efficiency, but they should not be relied upon or blindly trusted. They can make mistakes just like other software that attempts to organize data. After the software is run, a human should ensure that each document is accurately classified.
Which specific results from this experiment best support that argument?
	The results from Part 11 where we tested different media varieties and examples outside of the given three subjects. The machine provided incorrect results with three of the four tested documents. If I wasn’t making sure they were accurately being described, I may have overlooked a key problem with the sorting.
How should a historian present or use these results without treating the model's predictions as historical facts?
	A historian should always state what tools they used when presenting a project. The historian can use their own verification techniques to ensure they are working with healthy data. When presenting the data, the historian should have some indicator that the data was thoroughly checked and is truthful to the extent of their knowledge.
