# The Pipeline has 9 different steps

**1.** The models for each of the classes such as face recognition, facial landmark detection etc. are loaded. This involves connecting to the IECore network using the inference class. These models will provide outputs such as gaze angle  prediction vector for the gaze estimation class. This is done by using the inference engine on the intermediate representation of the model that has been loaded. Time to load the models takes on average 1000ms.

**2.** The user decides whether they want to do a live video analysis or a saved video analysis. From the input feeder class, OpenCV is used to capture the input file or the webcam stream. These frames are passed to a function which returns a batch of images for processing by the inference engine for each of the classes such as head pose analysis. For a life feed the batch size has to be low.

**3.** The face detection class takes a batch of frames as an input. It sends these frames to the inference engine using the face detection model. The inference engine returns co-ordinates for the bounding box of the user’s face if they are present in the frame. It returns a threshold value of the confidence that a prediction is true, that a face is present. It essentially outputs a cropped image of the user’s face, which is used in the facial landmark detection and head pose orientation models.

**4.** The facial landmark detection class takes the cropped image of the user’s face from the face detection class. It sends this cropped image to the landmark detection model, which processes it and returns predictions for the co-ordinates of five facial landmarks. These are the two eyes, two lip corners and the nose. We are only interested in the co-ordinates of the eyes as they will be used for gaze estimation.

**5.** Similarly, the head pose estimation model takes the same cropped face image. It sends it to the head pose estimation model. The model predicts three different head pose angles: roll, pitch, and yaw. 

**6.** The gaze estimation class takes the following as inputs: a square crop of the right eye  as an image, a square crop of the left eye as an image, roll, pitch, and yaw.  The output is a gaze direction vector. This is normalised and used with roll the calculate the gaze angles for both eyes.

**7.** The calibration function sets up a screen the size of the user’s laptop using TKinter. 9 points are plotted around the screen. The user is asked to look at each point for 30 seconds while the main program runs in the background. The gaze angles for looking at each of the nine points are recorded in csv files. An average gaze angle for each of the points is then calculated.

**8.** Linear interpolation is used to infer point of gaze on the user’s screen. It uses the 9 different gaze angles from the calibration stage to do this.

**9.** Gaze is shown on screen using OpenCV. The inferred point of gaze is taken as an input, and using the numpy circle function, a circle is overlayed on the user’s screen to indicate the area in which they are looking. 

