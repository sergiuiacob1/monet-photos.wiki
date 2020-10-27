## Mobile component
Android mobile application developed using Flutter. Allows the user to take pictures using the camera or upload images from gallery that will represent the input. This image is then sent to the REST API service in order to obtain the transformed picture. The app will also allow the user to apply other effects or filters on the image such as brightness regulation, contrast, resize, sepia etc. before or after the transformation took place.

From our analysis, these are the module requirements:
1. Must be cross-platform :run both on Android and iOS
1. Must be able to transform images in any of the popular formats: jpg, png, jpeg
1. Must be secure: a user might send personal photos over the network for transformation requests, so we will encrypt the user's data
1. Must offer refinement possibilities: the user might want to slightly change the brightness, contrast or saturation of the image or add custom effects
1. Must offer sharing functionalities: the transformation result should be able to be used as a standalone photo afterwards

## REST API service

## Image transformation module
