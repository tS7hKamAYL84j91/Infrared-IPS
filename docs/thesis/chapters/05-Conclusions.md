# Part V: Conclusions

This part of the paper provides a summary of the findings of the Project and is structured as follows:

- Project Summary: This section provides a general summary of the project findings and conclusions.

- Project Objectives Evaluation: Presents a review of the progress made towards meeting the project objectives set out in the extended project proposal[121].

- Reflections and Further Work: Highlights further work, either identified as part of the project proposal or discovered during the course of the project, which would merit further attention.

## Project Summary

The aim of this project was to explore the criteria an Indoor Positioning System would need to meet in order to support a Telecare package, and then to develop a prototype Indoor Positioning System suitable for assisting the elderly to remain in their homes.

### Part II Requirements

The project started with a broad review of the drivers and context for Telecare and Telehealth, including interviews with Senior Social Care Nurses and a Senior Manager from the private care sector. These interviews were supplemented with a review of the literature produced by the various telecare organisations, the government, and research and developments centres. All of these sources highlight significant interest from both the Private and Public Social Care sectors in the development of Technology to help support an increasing aging population to remain independent and engaged in the community [4].

Important ethical considerations when developing tracking technology for vulnerable people were identified, especially concerns over ‘tagging’ vulnerable adults. The solution selected attempts to balance the needs of privacy, autonomy, and safety by:

- Not requiring active participation of the care user, therefore avoiding any stigmatisation which can be attached to tagging and social alarms

- Avoiding the privacy issues associated with computer visions systems. It is not possible to identify targets using thermopile array sensors’ low-resolution images, however the images can be used to detect position with the possibility of using the generated images to identify position.

The project reviewed future trends in telecare, identifying the likely convergences of Telecare and Telehealth, and the emergence of 3rd Generation telecare solutions based on open standards.

The role of Indoor Positioning applications as a core sub-component was identified and used to influence the system design [18],  ensuring the Indoor Positioning System developed could be integrated into a wider Ambient Assisted Living application using open web standard.

The information gained from investigation was used to formulate a number of high-level constraints/requirements that an Indoor Positioning System for the Elderly in the home should comply with, including the need to be able to identify care users location at sub room level. Key use cases were identified for 2nd and 3rd Generation Telecare systems where Location is an important to the derivation context, and therefore action by the wider system including:

- Triggering the activation of lights when a care user starts moving around at night to help reduce the risk of falls [22].

- Monitoring Activities of Daily Living, e.g. Preparing Food, Sleeping, Hygiene [5].

### Part III Technology Survey and Selection

The project then moved on to complete a review of available Indoor Positioning technologies and research. A classification system for Indoor Positioning Systems was developed and summarised in the following figure. ![image24](../figures/thesis/image24.png)

This taxonomy was used in conjunction with an evaluation framework adapted to address the requirements and constraints identified in the requirements documentation process from frameworks proposed by Liu and Darabi [30].

The review was organised by location technology, and a subset of available technologies was selected based on their prevalence in literature or relevance to the requirements highlighted in the earlier part of the project, the criteria considered were accuracy, precision (or repeatability), scalability, robustness, and cost

The information gathered for each of the technologies was then qualitatively evaluated against the requirements described in Part II of the paper, with Thermopile Arrays emerging as the technology of choice. A summary of the advantages and limitations of the choice of technology is presented below.

Advantages: Infrared Thermopile arrays are cheap low-resolution sensors, which, like Passive Infrared sensors, can be retrofitted into existing properties with relative ease. They allow sub room level positioning, have low energy requirements, don’t invade privacy in the same way that a computer vision system might be perceived to, work without the need for ambient light and therefore can function at night, require no Care User actions, and can be deployed in all areas of the house.

Limitations: Infrared can be interfered with by changes in ambient temperature and ambient heat sources, such as lamps and heating, and objects such as polished aluminium with a low emissivity can generate infrared reflections creating false object detections. Also, like computer vision targets, objects can be occluded by other objects which are closer to the sensor, and objects which are too close together can lead to the two objects being classified as one due to the low resolution of the sensors [54], [98].

### Part IV – Design & Build

The design and build phase of the project started with the drafting of an Indoor Positioning system context which would allow low-cost assimilation into a broader 3rd Generation Telecare system.

An Architectural design for the Indoor Positioning Server was proposed, based on a layered architecture approach adapted from the work completed by Deak, Gu and Hightower [25], [28], [29]. Restful Web services, which utilise design patterns proposed by Kelly [93], were proposed as an open interface which would allow rapid integration with different 3rd Generation Telecare Applications.

The design process then moved on to the procurement of Thermopile Sensors, and a number of suppliers were reviewed including Irisys, Heimann, Panasonic and Melexis. In the end the Melexis MLX90620 sensor was selected, based on availability in the UK and cost (the prototyped sensors cost around £60 in total) [99].

The basics of thermopile arrays and electrical engineering were researched in literature, industry white papers, various open source projects, and Arduino notice boards and product data sheets for MLX90620. [96], [97], [99], [100], [122], [123] .

![image25](../figures/thesis/image25.png)

Figure 23 Example Prototype Sensor

A number of sensors were constructed using the Arduino microcontroller and JY-MCU Bluetooth Module, and an Arduino sketch was adapted from the code made available by Seidle [101] to facilitate a simple serial connection between the constructed sensors and the Indoor Positioning System.

The framework for an Indoor Positioning System, based on the architectural packages identified at the beginning of the design phase, was developed using Python 2.6 as a rapid prototyping tool. Various Software Engineering techniques and patterns were used, including Object Orientated Programming, and Layered Architecture and the Python PEP 8 Style guide [124]  was followed during the development of the application.

![image26](../figures/thesis/image26.png)

Figure 24 Real Time Object Identification and Visualisation

The Sensor and Location Rules layers (specifically the Measurement and Fusion models) of the application architecture were the development focus.

The Semantic Sensor Network working group’s final report heavily influenced the application domain model, and it aligned well with the architectural proposal for the system.

Finally, a number of location techniques and algorithms were explored and implemented within the Location Rules Layers, including:

- Grid Occupancy & Log Odds [98], [105]–[109], [125].

- Computer Vision Object Identification and representation using contours, patches, and centroids [111].

- Particle filters.

- Map matching.

The resulting system is capable of passively calculating Proximity and Angular Location Measurements based on the output of the Thermopile arrays.

These coarse measurements can be fused together to create a more precise Positional Location Measurement, which can facilitate sub-room localisation within the home.

## Project Objectives Evaluation

The research proposal for this project proposed a number of objectives, which should be met by the project. This section provides a review of the status of the core objectives for the project and highlights where further work is required.

- Complete and document a critical review of Indoor Positioning System solutions - the review will include implementation and evaluation of prototypes for different location technologies and techniques.

- Status: Complete

- The Part III of this report provides a substantial review of Indoor Positioning Systems, and proposes a framework for the categorisation and evaluation of the different technology options available.

- Identify key constraints/requirements for a Home Indoor Positioning System to support Elder Care.

Status: Complete

Part II of this report highlights the context and high level requirements which would need to be satisfied to produce an effective Home Indoor Positioning System which could then be incorporated into a 2nd/3rd Generation Telecare system.

- Produce, design, and develop a Home Indoor Positioning System to assist the Elderly to remain in their home, based on requirements and constraints captured.

Status: Partially Complete

Part IV of this report contains an overview of the design and development of a Home Indoor Positioning System Note: The design for the Arrangement Model layer has been proposed, but this part of the application has not been developed.

- Assess the effectiveness of the developed Indoor Positioning System by Completing controlled experiments such as taking fixed paths through the home and assessing the accuracy of the Indoor Positioning System Status: Outstanding

A key section missing from this report is the Implementation Results section. This section should contain a discussion of the effectiveness of the developed Indoor Positioning System. The evaluation work will be completed and submitted as an addendum to this report.

- Reviewing the accuracy against similar solutions identified as part of the literature review.

- Status: Complete

Part III of this report provides an overview of current research and products, along with the reported accuracies for the positioning systems which have been developed.

## Conclusion and identification of future work

The project set out to understand how an Indoor Positioning System could be used to support Social Care, and to explore the techniques and technologies which could be used to implement such as system.

The project produced original work that whilst it does not cover new areas of knowledge, is incremental to information found in the existing literature.

- Part II: Provides a distillation of the broad challenges faced by Social Care, is enhanced with information available from the industry and from literature, and also from interviews with a number of senior Social Care professionals, to define the placement of Indoor Positioning in relation to this challenge, and it proposes a number of high level requirement and constraints.

- Part III: Provides an abridged view of a number of key Indoor Positioning technologies and proposes a taxonomy for classifying them as well as a framework for evaluation.

- Part IV: Builds on the theory explored in Part III, and while the techniques used to develop the Object identification model are basic and common practice in their respective source fields, the application of Computer Vision to thermopile array is novel.

### Further Work

The following section provides an overview of the different areas which might be considered for further work:

- Part II  - Interaction Design: The implementation of Indoor Positioning Systems and wider Telecare platforms needs useable and positive experience if it is deliver its promised benefits. It would therefore be advantageous to complete a Human Computer Interaction study to understand how elements such as system set up, maintenance, data collection and reporting should manifest themselves for care users, informal carers, and the members of the Social Care multidisciplinary team [126].

- Part III – Indoor Mapping: Representation of indoor space is a key element in a successful Indoor Positioning System. Different approaches have been proposed, including semantic and spatial, and these different approaches can be useful in presentation and communication of tracking information, but need further work to investigate how the floor plan might be represented [120].

- Part III & IV Tracking - Development of an Indoor Positioning System that can identify individuals in the home [86].  Further investigation into emerging technology like capacitive floor tiles, which have the potential to track and identify people passively [33].

- Alternatively, leveraging the likely convergence of Telehealth and Telecare technologies over the next few years with the fusion of an active Location Sensor layer with the existing passive one - a good technology choice for this would be the new low-energy Bluetooth standard [82].

- Part IV Alternative Technology – Development, implementation, and comparison of two or more location technologies to determine which is the best fit for the requirements identified - e.g. Computer Vision or Device Free Passive WiFi location sensor & measurement models could be developed.

- Part IV –Development of Use Cases: The application could be extended to include support for one or more of the Social Care use cases identified in Part II, which would require the Indoor Positioning System to be integrated into a context aware computing environment such Homer or OpenAAL [127], [128]

- Part IV – Indoor Positioning System Enhancements: There are a number of engineering areas which merit further work to enhance the existing design work, including:

- Location Sensors: The application of Signal-processing techniques to the temperature data, to remove electrical noise and fluctuations from the data, while still tracking changes in the temperature of objects.

- Location Sensors: The MLX90620 sensors allow for sleep mode, where if no objects are detected the power consumption can be reduced. This capability is not currently used and it would be interesting to explore how the power consumption of the unit could be optimised, as this would facilitate the cost-effective and potentially wireless installation of the sensors into existing properties.

- Location Sensors: The current Serial Interface works well for demonstrations, although it would be beneficial to facilitate automatic discovery of sensors - approaches using such as using semantic web services have been proposed by Lanthaler et al. for the automatic discovery and integration of sensors [129].

- Location Rules Engine: The fusion of multiple types of sensor, e.g. Ultrasound ranging device and the Thermopile areas, would be an appealing exercise to see how additional measurements could be used to improve the accuracy of the developed system.

- Location Rules Engine: Development of a Indoor Positioning System that can support multiple persons in the home [86]. This would require object-tracking to be implemented in both the measurement and fusion layers and would result in some of the key requirements identified in Part II of the project being delivered.

- Location Rules Engine: Configuration to allow the sensors’ rotation to be modelled in 3 dimensions, as opposed to the current 2 dimensional orientations, which would facilitate the possibility of including people-counting and therefore room-level location measurements into the developed Indoor Positioning System.

(Word Count 17261)



---

[← Previous](04-System-Design.md) · [Contents](../README.md) · [Next →](06-References.md)
