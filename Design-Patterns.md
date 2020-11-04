# Mobile app
* Strategy to select the image from either camera or gallery;
* Business Logic Component - shares state between UI components;
* Observer - used by BLoC to notify UI components about changes in state;
* Decorator - apply image effects to the transformed image;
* Memento - save history of the transformed images;

# REST API service
Flask design patterns:
* Factory - used to create the routes via annotations;
* Builder - used to create http responses;
* Singleton to generate the server;
* State - used to differentiate behaviour between states;
* Observer - used for logging;

# Image transformation module
* Memento to serialize models;
* Factory Method - used to construct neural networks for different types of style transfer;
* Adapter - convert image to neural network input and vice-versa.

Pytorch:
* Façade - used by the Pytorch machine learning framework;
* State - used to monitor the state of the learning process;
* Observer - used for logs;
* Iterator - used to traverse the neurons/layers.