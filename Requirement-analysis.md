## Mobile component
Mobile application developed using Flutter. Allows the user to take pictures using the camera or upload images from gallery that will represent the input. This image is then sent to the REST API service in order to obtain the transformed picture. The app will also allow the user to apply other effects or filters on the image such as brightness regulation, contrast, resize, sepia etc. before or after the transformation took place.

From our analysis, these are the module requirements:
1. Must be cross-platform :run both on Android and iOS
2. Must be able to transform images in any of the popular formats: jpg, png, jpeg
3. Must be secure: a user might send personal photos over the network for transformation requests, so we will encrypt the user's data
4. Must offer refinement possibilities: the user might want to slightly change the brightness, contrast or saturation of the image or add custom effects
5. Must offer sharing functionalities: the transformation result should be able to be used as a standalone photo afterwards

## REST API service
The REST API service will be implemented in Python using Flask Framework. Also, to deploy it we will use Google Cloud Platform, using App Engine Service. 

From our analysis, these are the module requirements:
1. Must be secured against DDoS attacks.
2. Must limit the byte size of the image, to avoid overflow for the server.
3. Must ensure that the input/output image shape is a square where the edge is a multiple of 256 pixels.

## Image transformation module
Implemented in python, will consist of a neural network that will apply the Monet filter on a provided picture. This neural network will be implemented as a cycle-GAN and will be trained on a collection of 300 pictures representing paintings of Monet. These images have a size of 256x256 pixels. The resulting network will be evaluated as part of [this](https://www.kaggle.com/c/gan-getting-started/overview/evaluation) Kaggle competition by using Fréchet Inception Distances, which is a common technique to validate GAN networks.

Requirements:
1. Must be able to apply the Monet effect on a picture, regardless of size and without losing quality;
2. Must obtain a FID score below 40.5;
3. Must be able to apply the transformation itself in less than a second;
4. Must be able to accept different image formats;
5. Must send the image encrypted.


# Diagrams
<figure>
  <img src="https://raw.githubusercontent.com/sergiuiacob1/monet-photos/main/architecture/use_case_diagram.png">
  <figcaption>Use case diagram for the whole application</figcaption>
</figure>
<br>
<br>

<figure>
  <img src="https://raw.githubusercontent.com/sergiuiacob1/monet-photos/main/architecture/interactions_diagram.png">
  <figcaption>Interactions diagram for the entire application</figcaption>
</figure>
<br>
<br>

<figure>
  <img src="https://github.com/sergiuiacob1/monet-photos/blob/main/architecture/backend%20class%20diagram.png">
  <figcaption>Class diagram for image transformation module</figcaption>
</figure>
<br>
<br>

<figure>
  <img src="https://github.com/sergiuiacob1/monet-photos/blob/main/architecture/mobile_class_diagram.png">
  <figcaption>Class diagram for the mobile application</figcaption>
</figure>
<br>
<br>