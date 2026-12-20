# 07 – Design Update & Revised Code Structure

This addendum provides a brief overview of key design changes made since the formal submission of the project and a review of the revised code structure made available for the project demonstration

## Design Changes

The most significant design change made since the submission of the project is the refactoring of the core objects in the Measurement and Fusion Models to use the Observer Pattern [1, Ch. 5]. This pattern allows models to subscribe to sensor output and facilitates a ‘1 to many relationship’ between output and models, most importantly between the Measurement Model and Fusion Models. Conceptually the design allows for multiple measurement models to be applied to the same sensor output, for measurement model output to be incorporated into multiple fusion models and for fusion models to act as input into further fusion models.

![image1](../figures/addendum/image1.png)

Figure 1 IPS Measurement Model Observer Pattern - Architecture Overview

This design change is reflected in the following class model for the Fusion Model.

![image2](../figures/addendum/image2.png)

Figure 2 - Revised Fusion Class Model

The Fusion Measurement Model now subscribes to Location Measurement Events produced by the Angular Measurement Model. The base MeasurementModel class has the subscription to relevant location measurement events built into its instantiation method. Lastly a new method to publish measurement events has been developed.

In addition to the domain model changes, the application has been updated to write the output from the connected sensors and active measurement models along with any system wide messages to log files.

## Code Structure

The code structure remains as per Appendix C of the Final Project Report; new elements developed for the demonstration are highlighted in the figure below

![image3](../figures/addendum/image3.png)

Figure 3 Code Directory Structure

## References

[1] G. Zlobin, Learning Python Design Patterns. 2013.
