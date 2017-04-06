Welcome to the DJ-Mood wiki!

Format:
Link of site - Description

---------------------------------------------------------
JD

<br />

https://algorithmia.com/algorithms/deeplearning/EmotionRecognitionCNNMBP
<br />

Api that takes in the url of an image and ranks your facial expressions in 7 different possible choices. 
Happy, Neutral, Disgust, Sad, Angry, Surprised, Fear


<br />

http://nordicapis.com/20-emotion-recognition-apis-that-will-leave-you-impressed-and-concerned/
<br />

List of 20 potentially useful emotion recognition apis 

---------------------------------------------------------
Keisha
<br />
https://www.faceplusplus.com/ | 
demo: https://www.faceplusplus.com/attributes/

Website is free for up to 1000 API calls, it claims it can analyze facial attributes such as age, gender, smile intensity, head pose, eye status. The response is  sent back in JSON, also the sample code can be written in Python or Java -_-

---------------------------------------------------------
Peter

https://visual-recognition-demo.mybluemix.net/

Watsons visual recognition API doesnt have built in emotion detection but you can train classifiers.  Theoretically, this could be used to train an "emotion" classifier with pictures of the user's face in differing expressions.  A standard set of emotions could be gathered at new user setup, and more could be added at any time if the user posed for a new set of pictures.

Initial test - training a classifier with a collection of Trump faces - did not have encouraging results (Watson was not able to place an image definitively with 2 folders of 50 images, contrasting expressions).  The point on these classifiers may not be fine enough to work for this purpose at present.

---------------------------------------------------------

## WEBCAM & EXPRESS

a jQuery plugin for webcams:

https://github.com/infusion/jQuery-webcam

the implementation Kairos used in their example, under "WEBCAM PROCESSING" - little complicated and the actual request-response to the API is in PHP so we would have to do that differently, but the image capture functionality from here should also work for us

https://github.com/kairosinc/api-examples/blob/master/demo/detect/js/detectDemoApp.js#L110

Express basics

https://expressjs.com/en/starter/hello-world.html

An ERB-looking view engine to use with Express

https://github.com/tj/ejs

---------------------------------------------------------
Tom
[This blog post on the kairos website demonstrates the advantages of certain facial recognition apis over others (I think it is a little biased towards Kairos but after looking at it, Kairos may be the way to go.](https://www.kairos.com/blog/face-recognition-kairos-vs-microsoft-vs-google-vs-amazon-vs-opencv)

---------------------------------------------------------

