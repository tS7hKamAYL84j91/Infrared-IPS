# Part III: Survey of Indoor Positioning Technologies

Related Research Questions:

- What types of techniques and technologies are available to develop Indoor Positioning systems?

- How accurate and precise are the solutions built using different Indoor Positioning methods/technologies, both individually and in combination with each other?

- How can existing infrastructure in the home be used and/or modified to develop a home Indoor Positioning System?

Over the 10 years since the Global Positioning Systems (GPS) ‘Selective Availability’[27] was discontinued, Outdoor Positioning Systems have become ubiquitous with the inclusion of GPS receivers in Smart Phones, Car Navigation Systems, and Cameras. The extension of the outdoor positioning capabilities offered in these devices to positioning indoors, where the signal from the GPS satellites becomes too weak to be used usefully, requires different technology solutions

This part of the paper provides a summary of the various solutions to the problems facing Indoor Positioning. It is structured as follows:

- Classification of Indoor Positioning Systems: Introduces the taxonomy used to organise Indoor Positioning Systems, and the evaluation framework used to summarise the effectiveness of the solutions is introduced.

- Indoor Positioning System Survey: A survey of Indoor Positioning research and commercial products classified and evaluated according to taxonomy and evaluation framework.

- Indoor Positioning System Technology Selection: This section summarises the primary technology choice for the project.

## Classification of Indoor Positioning Systems

Indoor Positioning Systems can be grouped using the following classifications: System Architecture, Technology, and Techniques.

### Location System Architectures

Using a layered style of architecture the Location System Architecture can generally be broken into 3 layers [25], [28], [29]:

- Location Sensors: Different Location Technologies are used to collect data on the users and their devices. The Location Sensor layer can classified as either Active or Passive [28] . Active sensor networks require the user to participate by carrying a device or wearing a tag. Passive networks don’t require any direct participation by the user. Additionally, the layer can also be divided into Network and Dedicated Infrastructure and Infrastructure-less based approaches [29]. Network based approaches make use of existing network infrastructure whilst Non-Network approaches require dedicated equipment for positioning. Infrastructure-less approaches do not require any fixed infrastructure to determine position.

- Location Rules Engine: The Location Rules Engine takes the raw Sensor Data and converts it into Spatial, Network, or Descriptive Location information. The system topology for the rules engine can be divided into the following four categories [30]:

- Remote Positioning: The network completes the positioning calculations.

- Self-Positioning: The mobile unit completes the positioning calculations.

- Indirect Remote Positioning: The mobile unit completes the positioning calculations and passes to the network for action.

- Indirect Self-Positioning: The positioning calculations are completed by the network, as passed to the mobile unit for action.

Functions supported by this layer include Measurement (transcription of raw sensor data into location measurement), Fusion (time stamped location and tracking of individual targets), and Arrangement (rules for proximity between two or more objects and translation between different co-ordinate systems) [25].

- Location Application: These applications use the information created by the lower levels to create context sensitive applications, e.g. Triggering of a wandering alert based on time, previous and current location information, and potentially rules provided by the user.   [25] Note: Location Applications will not be used to categorise Indoor Positioning Systems and are included here for completeness.

### Location Technologies

The technologies that underpin the Sensor Layer can generally be categorized as Optical, Audio, Electromagnetic Radio Waves, and Inertial based technologies. In addition, a small number of solutions use Electrical Inductance or Air Pressure sensors to determine location.

As noted in the architecture section, the solutions which use these technologies either make use of existing network infrastructures or have dedicated equipment which can be deployed, either based on a static infrastructure (e.g. GPS Satellites) or which are infrastructure-less (e.g. Inertial Sensors).

### Location Techniques

Techniques for determining location have a long history, starting with contextual navigation based on landmarks, moving through the use of Compass and Celestial bodies, and on to modern navigation techniques using Radio waves, Cellular Networks, and Satellite-based navigation.  The techniques used for Indoor Positioning often used fixed references in a manner similar to traditional navigation techniques and can be grouped as follows [25], [30], [31, Ch. 3].

- Angulation:  The angles at which signals arrive at the receiver from two or more reference points (base stations) are measured, and these measurements are used to create a system of equations which can be solved to find the position of the receiver. The angle of arrival can either be measured using a directional antenna or by measuring the phase properties of the signal.

- Dead Reckoning: The new position is calculated based on the history of movement associated with the target. The movement history is based on a set of vectors that define the heading and distance moved. The new position is calculated relative to a starting position, which is ideally a known reference point.

- Lateration: Lateration is a technique used to determine position based on the range from three or more reference points. The range from reference points can be based on the time it takes for the signal to travel from the reference point to the target (the range is then the time taken multiplied by the speed of the medium used to transmit the signal). Once multiple ranges have been found the position can be calculated by determining the intersection of circles or hyperbola defined by the reference point and range measurements.

- Proximity:  A basic method for locating a target, proximity techniques use the immediacy of the target to a reference point, and this can be done either based on the assumption that the underlying technology has limited range (e.g. for RFID tags) or by measuring the Received Signal Strength from a number of reference points and selecting the strongest.

- Scene Analysis: Mathematical matching techniques are used to find the best match to the data previously captured, and this match is then used to position the target. For example, Radio Frequency-based scene analysis, also known as Fingerprinting, positions the target by comparing the observed received signal strengths with a database of previously captured information which has been mapped to locations.

### Evaluation Criteria

It has been understood for some time that performance of location systems cannot solely be based on Accuracy [32]. The qualitative evaluation criteria defined by Liu and Darabi [30] will be used to assess surveyed solutions; the criteria includes accuracy, precision, complexity, robustness, and cost:

- Accuracy: Is a statistical measure of the error between the reported position by the system and the ground truth, and is normally represented by the mean distance error.

- Precision (or repeatability): Is a statistical measure of the distribution of the reported position without reference to a ground truth.

- Complexity: Complexity is an attempt to qualify the hardware and software challenges required to set up the Indoor Positioning System, including the need for specialist equipment and the computational overhead of the location algorithms required to support the solution.

- Scalability: Scalability of the solution needs to be reviewed from two dimensions:

- How well does the solution scale to support multiple devices?

- How well does the solution scale to support and wider geographic areas?

- Robustness: How well does the solution function if there is a partial or total loss of the signals available from the reference point/base stations – can it continue to provide location information, and to what level is the accuracy and precision impacted?

- Cost: The upfront installation and running costs for the positioning system are considered.

## Indoor Positioning System Survey

The following section summarises a number of important solutions to Indoor Positioning, including Inertial Navigation, Optical, Ultrasound, Infrared, RFID, Bluetooth and WiFi.  This is not an exhaustive list and other solutions including Sound and Electrical Inductance[33] have also been proposed.

### Inertial Sensors

As Micro Electro Mechanical systems have become cheaper it has been possible to add Accelerometers, Gyroscopes, Barometers and Magnetometers to portable and wearable devices, and this has spurred on significant interest in the use of these cheap sensors for Indoor Positioning.

Commercial Products: Sense Platform’s FreeMotion library [34] allows access to processed MEM sensor data to provide context awareness and positioning to other applications on android phones.

Use within Elder Care Domain: D’Souza et al. used inertial sensors in conjunction with wireless nodes to track patients with dementia in a elder care home [35].

#### Classification



| Taxonomy | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- |
| Classification | Active | Infrastructure-less | Inertial | Dead Reckoning |

#### Overview

The user is required to carry a device, containing inertial measurement sensors, which may be either fixed to the body in a strap-down configuration (e.g. a sensor attached to the foot, or waist with known configuration [36]) or unconstrained (e.g. a smart phone [37]).

Although inertial navigation does not mandate any additional infrastructure, all positions estimated are relative to each other and an initial fix may be required. This can either be done manually or by using existing GPS, WiFi, or other Radio Frequency technology. The following sensors are most commonly used for Inertial Navigation:

- Accelerometers - for Step Detection and Step Length calculation

- Gyroscopes  - for Step Detection and Heading estimation

- Magnetometer (Compass) - for Heading estimation

- Barometer – to determine vertical position (building floor or geographic terrain matching)

The basic technique for positioning targets using Inertial Sensors is Pedestrian Dead Reckoning (PDR). PDR typically involves 3 key activities, these being Step Detection, Step Length Estimation, and Heading or Change in Heading Estimation [38]. Various solutions have been proposed for Step Detection including Peak Detection [39] and Zero Crossing [36]. The information used is generally based on accelerator data and is treated as a noisy signal with steps like low-pass filters being applied to remove higher frequency changes in acceleration, which are not related to the act of walking. Step Length can either be derived statically, as a function of the person’s height and sex, or dynamically, using either the vertical hip displacement as a proxy for step distance or step frequencies which have been shown to be well-correlated with walking speed and therefore step length [38], [40]. Finally, Headings can be derived from integrating the signals from gyroscopes to get an estimate of Heading Change along with signals from magnetometers to provide absolute Heading information [20].

Harle [38] highlights a number of areas of future research for Inertial based systems including:

- Unconstrained Sensor Site: Mobile devices offer unique opportunities and challenges for Inertial-based systems. Solutions must cope with changing sensor orientation and the possibility that the phone is not facing the direction of movement.

- Battery Power Requirements: When implementing solutions in portable devices consideration needs to be given to the draw on the battery. Optimisation techniques to reduce the use of the Accelerometer, Gyroscope and Magnetometers will also need to be developed.

- Processing Power: In a similar way to battery life, the utilisation of mobile device CPUs needs to be considered. Most of the current solutions are based on desktop computing, and consideration needs to be given on how signal processing and particle filter algorithms can be optimised for use on mobile devices.

#### Evaluation



| Criteria | Rating | Description |
| --- | --- | --- |
| Accuracy | 0.6-1.5 meters  ~1% of Journey Length [41] | Accuracy depends largely on the position of the Inertial Sensors (sensors mounted on the foot provide the best accuracy as the drift error can be reset). In addition, correct/probabilistic algorithms such as map-matching using particle filters can be applied to further increase accuracy. The best accuracy reported is based on a journey through a 3 story building with a foot-mounted INS with particle filter applied to align the position with the known building constraints. [42]  Other accuracy ranges are based on the Survey completed by Harle, again based on additional map-matching processes. [38] |
| Precision | 95% | Precision is affected by similar constraints as accuracy. Additional processing on top of the initial sensor-capture can improve the precision. The recorded precision is based on the same set up as the accuracy. |
| Complexity | Low | The integration of MEMS into devices means that they are readily available commercially, with little or no additional infrastructure to implement. |
| Scalability | Low | Typically, errors in positioning are reported at 3%-10% of distance travelled. The sensors can only position one person at a time. |
| Robustness | Low | The solutions are subject to drift as errors in the various sensors are compounded over time. This can be addressed by various additional computation approaches such as map filtering. [42, Ch. 5] |
| Cost | Low | MEMS are low cost and are incorporated into many commercially available devices. There are no upfront costs for infrastructure, as devices can communicate data over existing communications networks. |

### Computer Vision

The robotics community pioneered the concepts of computer vision, and in the late 1990’s the first research into how vision could be used to support pedestrian and augmented-reality applications was completed [43]. Two types of solutions are explored in research - ego-motion using a mobile sensor and static camera tracking moving objects.

Commercial Products: None identified.

Use within Elder Care Domain: Zouba et al. used video cameras in conjunction with a selection of binary sensors (e.g. door contacts) to categorise activities of daily living [44].

#### Ego-motion

##### Classification



| Taxonomy | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- |
| Classification | Active | Infrastructure-less | Optical | Scene Analysis |

##### Overview

Computer Vision-based solutions based on ego-motion require the target to carry a camera, either by hand or attached to the body [45]. Imaging sensors of varying degrees of quality are used. Supplementary equipment such as lasers or IR projectors can be used as noted above to provide markers. Images captured are resolved to a location either by matching images to pre-stored building models and/or images, by coded markers, or via the projection of markers using infrared or lasers. [45]

Chen [46] summarises the various Scene Analysis techniques used Image processing as:

Line detection - Canny Edge Detection, Hough Transform

Corner Detection - Harris Corner Detection

Vanishing point calculation

Feature Detection - Scale Invariant Feature Transform - SIFT

Optical Odometry – Similar to dead reckoning explored in the previous section, but based on changes in consecutive images. [45]

Simultaneous Location and Mapping - SLAM

Random Sample Consensus – used to reduce the impact of errors on visual calculations.

Scene analysis information can then be used to search a reference database of images, or geo models, and/or compare successive images. The latter allows for a relative position to be calculated based on no prior information about the environment.

##### Evaluation



| Criteria | Rating | Description |
| --- | --- | --- |
| Accuracy | &lt;1cm – 30cm | High levels of accuracy can be achieved using Vision- based systems, with industrial applications achieving sub-centimetre accuracy.  Mobile phone-based solutions have reported accuracy of around 1 - 30cm. [45] |
| Precision | Not Reported | In general precision is not reported, however for the mobile phone-based solution reported error rate if no features were occluded was in excess of 90% for the report accuracy of 30cm. [47] |
| Complexity | Medium | A reference model has to be built, and either the site needs to be surveyed or reference markers with known locations have to be placed into the environment as part of the deployment of the solution. The algorithms used to determine features tend to be computationally heavy and require reworking for use on portable devices [46] |
| Scalability | High | The visual solutions (certainly for pedestrian positioning) scale well in both the density of supported targets and the size of the area it is possible to cover. [45] |
| Robustness | Low | Light, camera quality, and speed of movement can all degrade the performance of a vision-based solution. It is possible to address this but at the cost of increased computing power. |
| Cost | Low (Industrial applications High) | The costs of the solutions range from &lt;£20 to >£10K dependent on the type of camera selected. In general, pedestrian tracking solutions are low cost. [45] |

#### Static Camera

##### Classification



| Taxonomy | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- |
| Classification | Passive | Dedicated Infrastructure | Optical | Scene Analysis & Angulation |

##### Overview

Typically with Static Camera-based positioning the target does not need to actively participate in the positioning process. However, to increase the robustness of the solution the target is fitted with a marker, for example the Robot monitored by Boochs et al. [48]. Imaging sensors of varying degrees of quality are used in conjunction with supplementary equipment such as LED markers [48], and these sensors are deployed at fixed positions in the area to be monitored.

Positioning techniques used by Static Camera solutions include:

- Background Subtraction – Targets in the room are identified by measuring the mean & variance for each pixel in an empty room, and any changes from this are used to trigger the identification of a target ‘blob’ [43], [49]

- Blob Connection – The blobs detected are joined together to create the target [43].

- Colour Analysis – The colour composition of targets is analysed and used to track the targets

- Triangulation is used to estimate depth by capturing the image from two or more cameras with known positions

##### Evaluation



| Criteria | Rating | Description |
| --- | --- | --- |
| Accuracy | &lt;1cm – &lt;1m | High levels of accuracy can be achieved using Vision- based systems, with industrial applications achieving sub centimetre accuracy. [42, Ch. 2.1.2.5 Vision]  Other solutions such as the EasyLiving [43] project and the low cost solution proposed by Tappero [49] achieve sub-meter accuracy. |
| Precision | Not reported | In general precision is not reported and, in a number of cases, cannot be guaranteed because the solution is susceptible to sudden changes in the lighting or partial occlusion of targets. |
| Complexity | Medium-High | The installation of the solutions can range from simple deployment of low-cost images sensors to the management of multiple camera arrays and precise control of markers. Software to process images and compensate for errors involves some computationally heavy algorithms. |
| Scalability | High | The visual solutions (certainly for pedestrian positioning) scale well in both the density of supported targets and the size of the area it is possible to cover. [45] |
| Robustness | Low | Light, camera quality, and speed of movement can all degrade the performance of a vision-based solution. It is possible to address this to certain extent, but at the cost of increased computing power. |
| Cost | Low (although Industrial applications can be High) | The costs of the solutions range from &lt;£20 to >£10K dependent on the type of camera selected. In general pedestrian tracking solutions are low cost. [45] |

### Infrared

Infrared was the basis for one of the earliest Indoor Positioning Systems, the Active Badge developed by the Olivetti Research Laboratory in the early 1990’s [50], and it still remains the archetype for Active Infrared location systems. The solution was limited to providing symbolic positioning based on proximity to a IR beacon and was affected by fluorescent lights and sunlight which prevented the signal from being identified [28]. Passive Infrared systems are used to detect presence in a number of research papers and commercial offerings, specifically in the security, building automation, and tele-health domains. Passive Infra systems are explored further below.

Commercial Products: Irisys use thermal imaging technology to provide solutions such as people counting, security, and health care, while the ambient assisted-living proposition is at the time of writing still in the research phase [51].

Use within Elder Care Domain: Campo et al. used passive infrared sensors to monitor the activities of daily living of a elder person in a care home [23].

#### Classification



| Taxonomy | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- |
| Classification | Passive | Dedicated Infrastructure | Electromagnetic Radiation - Infrared | Proximity/ Angulation |

#### Overview

The target’s body heat generates infrared electromagnetic radiation, which can be used to trigger the infrared sensors. [52]

Note: Human skin temperature is 23-34°C, and at this temperature the maximum radiation emittance lies in the near infrared spectrum. [53]

Dedicated Infrared sensors are deployed in known fixed positions to capture heat emitted by the targets, and these sensors can be pyroelectric, microbolometer, or thermopiles [52], [54].

- Pyroelectric sensors are low-cost, but when used in motion detectors they can only detect changes in temperature.

- Microbolometers array are arrays of thermally isolated temperature dependant resistors and are used in infrared cameras. However, they are costly and require their temperature to be carefully managed.

- Thermopile sensors can be produced as low-resolution line and array sensors. They are low-cost and can detect objects with temperatures different to the ambient temperature. The main current application is for contactless temperature measurement.

Simple Passive Pyroelectric sensors are suitable for detecting motion in proximity to the detector, and as such can be used with simple proximity detection [55]. A number of extensions to basic proximity detection have been proposed, including zone-tracking to estimate location [56], [57] and enhancements with other positioning technologies, including  Zigbee radio, & pressure mats [55], [58]

The use of Angulation has been researched using multiple Thermopile imaging arrays enhanced with probabilistic-based filters to support tracking of multiple targets [53]

#### Evaluation



| Criteria | Rating | Description |
| --- | --- | --- |
| Accuracy | &lt;1m, Room Level | Reported accuracy for solutions have been around the 30cm mark, where multiple sensors or thermo sensor arrays have been used [53] |
| Precision | Not Reported | Precision is not reported in the papers surveyed |
| Complexity | Medium-High | Sensors need to be installed and in some cases calibrated to ensure that algorithms output is optimised |
| Scalability | Low | Current research topics are dealing with multiple occupants in a single room [52] . The solution scales well for positioning indoors, but due to the short range nature of Infrared additional infrastructure will need to be installed |
| Robustness | Medium | Infrared can be interfered with by changes in ambient temperature, targets that remain motionless (dependant on the sensor used), and ambient heat sources, e.g. lamps and heating – these are currently areas for further research [52] |
| Cost | Low | Infrared sensors are widely available and used as part of existing commercial offers for home security. |

### Radio Frequency Identity (RFID)

Radio Frequency Identity (RFID) was originally designed as a contactless low-energy replacement of smart card systems. RFID facilitates the automatic identification of targets and so the technology is used extensively in access control, supply chain and logistics, and for key-less entry into cars. Because it is based on Radio Waves, RFID can also be used to locate the target it identifies, and this along with the low cost of the component parts, low power consumption, and effective range and simplicity has meant that it has become the mainstay of commercial Real Time Location Systems over the past 10 years [46, Ch. 4], [59, Ch. 8].

Commercial Products: Multilux [60] and Zebra [61] are two examples of commercial RFID-based Real Time Location Systems (RTLS)

Use within Elder Care Domain: Kim et al. proposed an RFID based solution to monitor activities of daily living for an elder living at home.[62]

#### Classification



| Taxonomy | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- |
| Classification | Active | Dedicated Infrastructure | Electromagnetic Radiation – Radio Waves | Proximity  Lateration  Angulation  Scene Analysis |

#### Overview

The majority of the solutions available or proposed in literature are Active, requiring the target to carry a reader or a tag.

There are limited research papers on Device-free Passive systems, which position people based on the interference they create in an existing RFID network [63]. A dedicated infrastructure made up of one or more of the following components Readers (also known as interrogators), Controllers, and Tags (also known as transponders) [46, Ch. 4] is required to be deployed. RFID systems use Low Frequency (LF), High Frequency (HF) and Ultrahigh Frequency (UHF) bands. Two types of interaction occur between tags and readers: inductive coupling is used as a basis for communication for LF and HF, while UHF based systems tend to use Propagation coupling.

Tags can be Active or Passive referring to how they are powered. Active tags have their own power source whilst Passive tags use the energy from the magnetic or electromagnetic fields created by the reader. Passive tags have a reading range of up to 10m, whilst active tags can be read over a range of several hundred meters [46, Ch. 4].

The infrastructure has two main topologies - mobile Reader with fixed Tags and mobile Tags with a fixed reader [62].

Multiple techniques can be used with RFID systems to estimate location. The basic approach is to use Proximity, and this can be done either at choke points (e.g. doors), or within cells based on the range of the RFID solution or Zones of influence identifying where reader footprints overlap [46, Ch. 4], [59].

Lateration can be used to determine the position of a target based by using Time of Arrival, Time Difference of Arrival, or Received Signal Strength (RSS) measurements to determine the distance of the target from three or more readers. Angulation is used with directional antenna built into two or more readers to determine the location of a tag. Finally, scene analysis can be used using RSS fingerprints to estimate the location of the user [46, Ch. 4], [64].

#### Evaluation



| Criteria | Rating | Description |
| --- | --- | --- |
| Accuracy | &lt;1m – 3m | RFID positioning has been constantly improving from 3m in the early SpotOn solution [65] to  recent papers highlighting an accuracy of 62-168cm [66], and a number of papers summarized by Fortin-Simard et al. [67] suggest sub 10cm accuracy is possible in the laboratory.  Recent papers on Device Free Passive solutions have reported accuracy of 0.4-1.4m [68]. |
| Precision | Not reported | Precision is not generally reported as defined. |
| Complexity | Low-Medium | Readers and/or tags need to be deployed and arranged. RFID infrastructure is a well-understood technology.  Configuration of tags as landmarks and calibration of the system is required for a number of solutions, in particular where scene analysis is used. The air interface and API for Real Time Location Systems using RFID are covered by two BSI Standards [69], [70]. |
| Scalability | High | By varying the tags from passive to active, the RFID positioning solutions can scale from meter level to several hundred meters, although this does require significant investment in the deployment of large numbers of Readers. The algorithms used can be computationally heavy, which results in time to fix locations that can be multiple seconds. Optimisation of some of the algorithms is being explored in recent papers [71]. |
| Robustness | High | The Technology used is mature and well understood. UHF does not perform well in the presence of metal and liquid, which may interfere with the strength of signals received, and therefore reduce accuracy of the overall solution[59, Ch. 11]. |
| Cost | Low | Passive tag-based tracking with a limited number of beacons is a minimal investment. The cost of passive tags can be less than £0.20. |

### Bluetooth

Ericsson initially conceived Bluetooth as a low-cost, low-power RS-232 wireless replacement solution, and as such it is connection orientated. The network topology for Bluetooth, known as a piconet is based on a peer-to-peer communications within a proximity network, which allows the formation of personal area networks and allows federation of personal devices such as tablets, headphones, and mobile phones. Bluetooth is readily available in modern phones and as such has been the focus of a number of papers and Thesis that utilize the technology for positioning.

One of the more exciting developments was recent the launch of Bluetooth Low Energy in 2010. Bluetooth Low Energy is a new technology and is currently the lowest possible power-consuming wireless technology that can be built [72]. The Bluetooth Low Energy technology has the concept of presence detection using a connectionless advertiser-scanner model. There are now some commercial products becoming available, e.g. iBeacons, Tòd, however there appears to be limited open research into the use of Bluetooth Low Energy for Indoor Positioning [73].

Commercial Products: indoo.rs [74] & estimote [75] offer a Bluetooth-based positioning Software Development Kit for iOS based on iBeacons (Apple’s implementation of the Bluetooth 4.0 standard). Both of these solutions use a Self-Positioning rules engine.

Zonith [76] offers a ‘Classic’ Bluetooth-based Real Time Location System, based on Bluetooth beacon approach where the location rules engine uses the Remote.

Use within Elder Care Domain: Kelly et al. used classic Bluetooth with Remote Assisted rules engine to track the movement of an elder around the home [77].

#### Classification



| Taxonomy | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- |
| Classification | Active | Dedicated Infrastructure | Electromagnetic Radiation – Radio Waves | Proximity  Lateration  Scene Analysis |

#### Overview

The target has to carry a mobile phone or a Bluetooth peripheral (e.g. headset, watch, bracelet) [78]. This Bluetooth-enabled device typically interacts with a network of beacons that are set up at known locations. Low cost beacons have been created from Bluetooth headsets, powered USB hubs and cooking foil, the latter used to reduce the footprint of the cells to allow for finer grain positioning [79].

Bluetooth uses the unlicensed industrial, scientific andmedical radio band of 2.4 GHz (ISM) to manage carrier contention.  It utilises two key schemes both based on the clock of the device taking the role of master within the piconet, which ticks at 312.5μs intervals

- Slot-based protocol; the master device transmits on even slots and receives packets from slave devices in odd slots. Packets are allowed to be 1, 3 or 5 slots in length, but the start of the packet communication always conforms to the even/odd rule.

- Frequency Hopping Spread Spectrum; this is a process of rapid switching between radio frequency channels in a pseudo-random sequence. Bluetooth breaks the available spectrum into 79 channels (in the majority of countries), and channels are selected based on the sequence defined by the Master device’s device address and clock value.

RSSI is the predominant metric used to determine the position for Bluetooth positioning systems, and the simplest model is where the Bluetooth beacon with the highest RSSI is selected, and location is reported as a proximity to the cell [46, Ch. 13]. Lateration is generally approached by measuring RSSI from a number of beacons and calculating distance based on path loss formulas [78], [80]. Scene Analysis in the form of RSSI fingerprinting can be used to determine the position of a target. However, because Bluetooth is a mobile ad-hoc network, the RSSI fingerprints are subject to significant change and need to be made more robust using probabilistic algorithms [81].

Wang et al. [78] summarise the difficulties using other methods such as Angle of Arrival (low-cost Bluetooth devices don’t have antenna arrays) and time of Arrival (no time synchronisation in Bluetooth standard)  based on the constraints of the Bluetooth standard.

#### Evaluation



| Criteria | Rating | Description |
| --- | --- | --- |
| Accuracy | 2-5 meters | Accuracy reported for Bluetooth is generally between 2-5 meters [46, Ch. 3], [78], although as noted it can take up to 10 seconds to generate the information required by the discovery process to position the target. |
| Precision | N/R | Not reported |
| Complexity | Low-Medium | The components that make up a Bluetooth locating network are in general commodity items. There is a dedicated infrastructure that needs to be deployed and mapped at the beginning of the process, but in general the Bluetooth beacons are maintenance-free once deployed. |
| Scalability | Medium | Bluetooth has limited range and therefore infrastructure needs to be deployed every 15-20 meters to achieve the accuracy highlighted. |
| Robustness | Medium | The key challenges for using Bluetooth for positioning are the length of time it can take to discover devices and enquiry, which can take up to 10 seconds [59, Ch. 11], the robustness of this process, and the reliability of the RSSI value, which is vendor specified and can vary based on interface.  It should be noted that Bluetooth LE should address the discovery issue and supports advertiser-scanner topologies over a reduced set of channels [82]. Advertisements can be broadcast at intervals between 20ms and 10.28 seconds depending on the application, and scanners can be configured either to periodically or constantly scan. The other important difference is that the advertisement packet can contain useful data such as Transmitted power, and RSSI, as well as the device identity [73, Ch. 13.2]. |
| Cost | Low | Bluetooth is a mature standard-based technology with a low-power footprint. |

### Wi-Fi

WiFi is at the time of writing the most prevalent method for determining location indoors, with providers such as Google, Apple (with the recent purchase of WiFiSlam), Skyhook, Navizon, Ekahau, Qubulus and Indoo.rs all offering WiFi-based indoor positioning products. The use of WiFi signals is attractive, as the vast majority of smartphones have WiFi capabilities and WiFi signals are now ubiquitous in both private and public spaces.

Commercial Products: See Qualbus blog for a current list of WiFi based solutions [83].

Use within Elder Care Domain: Chandrasekharapuram et al. proposed a solution to track elderly/patient location within the home using WiFi Fingerprinting.  This solution appears to pre-date the majority of other WiFi development, which has subsequently seen a number of commercial offerings made available [84]. There are a number of Healthcare sector-related solutions, such as Aeroscout, that specialise in tracking staff and patients using WiFi tags [85].

#### Classification



| Taxonomy | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- |
| Classification | Active/Passive | Infrastructure Reuse | Electromagnetic Radiation – Radio Waves | Proximity  Lateration  Scene Analysis |

#### Overview

Targets typically carry a WiFi-enabled device (e.g. Mobile Phone) or tag (e.g. ekahau WiFi Tags). In addition, a smaller set of research has been completed using the interference a human body has on WiFi signals to create Device Free Passive positioning systems [86]–[88].

One of the key benefits of WiFi positioning solutions is that they are built to utilise the existing WiFi networks deployed in public and private buildings. There are two key system topologies, including a Client-based topology, which reuses the WiFi and processing capabilities inherent in modern smart phones to determine the position based on the WiFi signals that are being received by the mobile station. Alternatively, the network-based topology uses the WiFi signal information collected from base stations to determine the position of a target using a centralised location server.

Wireless LANs utilise the 2.4 GHz unlicensed ISM radio bands. The network topology of a Wireless LAN is made up from Basic Service Sets (BSS), which are collections of nodes that can communicate with each other in the Service Area defined by the radio coverage of each of the nodes. Basic Service Sets can either be Independent (Ad-hoc), used to create peer-peer networks for a short period of time, or Infrastructure BSS, which use Access Points to manage all communications within Basic Service Set. The simplest technique to employ is based on proximity, where the target’s location is associated with the location of the infrastructure node with the strongest Received Signal Strength (RSS) [59]. Trilateration can be used once the distance of the target from the WiFi infrastructure nodes has been established. Distances can be estimated by using path loss models and Received Signal Strength [89] Time of Arrival [90].

#### Evaluation



| Criteria | Rating | Description |
| --- | --- | --- |
| Accuracy | 1-5m | WiFi-based Indoor Positioning Systems have a reported accuracy of 1-5m [28], [59].  Note: 5m is considered to be the cut-off point for being able to support in room positioning |
| Precision | 50% | The accuracy reported for WiFi-based systems is around 50% for the high-end accuracy figure and 95% for the lower accuracy figure [28], [59]. |
| Complexity | Low | WiFi solutions can be deployed over the top of existing architecture; for fingerprinting or landmark-based models additional training activities need to be undertaken as part of the solution deployment. |
| Scalability | Medium-High | Client-based architectures scale both in terms of the number of devices supported and the area that can be covered. Devices do not need to be attached to a network to use it to determine a location. |
| Robustness | Medium | There are two main issues that affect the robustness of WiFi solutions. The first is that path fade models which use RSSI do not always provide an accurate distance, due to external environmental effects such as multipath fading and aliasing. The second is that RSSI fingerprinting models need to deal with dynamic environments where the scene analysis for a particular location can change with the addition of new access points, or even just the number of people in the location at any one point in time. |
| Cost | Low | WiFi solutions can be deployed without any additional investment in hardware. The Network Interface Cards present in most handheld devices are capable of reading RSSI values, and this, coupled with the ubiquitous WiFi access points, mean that this is a cost-effective method of indoor positioning for both commercial and private properties. |

## Indoor Positioning Technology Selection

A summary of the findings from the survey is presented below: -



| Technology | Accuracy | Precision | Complexity | Scalability | Robustness | Cost | User Participation | Sensor Infrastructure | Technology | Technique |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Inertial Sensors | 0.6-1.5 meters | 0.95 | Low | Low | Low | Low | Active | Infrastructure-less | Inertial | Dead Reckoning |
| Computer Vision (Active) | &lt;1cm – 30cm | Not Reported | Medium | High | Low | Low (Industrial applications High) | Active | Infrastructure-less | Optical | Scene Analysis |
| Computer Vision (Passive) | &lt;1cm – &lt;1m | Not reported | Medium-High | High | Low | Low (although Industrial applications can be High) | Passive | Dedicated Infrastructure | Optical | Scene Analysis & Angulation |
| Infrared | &lt;1m - Room Level | Not Reported | Medium-High | Low | Medium | Low | Passive | Dedicated Infrastructure | Electromagnetic Radiation - Infrared | Proximity/ Angulation |
| RFID | &lt;1m – 3m | Not reported | Low-Medium | High | High | Low | Active | Dedicated Infrastructure | Electromagnetic Radiation – Radio Waves | Proximity Lateration Angulation Scene Analysis |
| Bluetooth | 2-5 meters | N/R | Low-Medium | Medium | Medium | Low | Active | Dedicated Infrastructure | Electromagnetic Radiation – Radio Waves | Proximity Lateration Scene Analysis |
| WiFi | 1-5m | 0.5 | Low | Medium-High | Medium | Low | Active/Passive | Infrastructure Reuse | Electromagnetic Radiation – Radio Waves | Proximity Lateration Scene Analysis |

The information gathered for each of the technologies was then qualitatively evaluated against the requirements described in Part II using a Pugh Matrix [91]. The weightings for the identified criteria were derived from the consultations with the various health care professionals and the subsequent literature review.  It should be noted, however, that they represent the author’s own views.

A summary of the analysis is shown in the table below:



| Requirement Id | Criteria (Weight) | Inertial Sensors | Computer Vision (Passive) | Infrared  (Thermopile Arrays) | RFID | Bluetooth | WiFi (Passive) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F.01 | Sub-Room Accuracy (+) | + | ++ | o | o | - | - |
| F.02 | System must not require action from User (++) | -- | ++ | ++ | -- | - | ++ |
| F.03 | Identification of Stationary Targets (o) | + | + | o | + | o | o |
| F.05 | Support for Multiple Targets (o) | -- | ++ | o | ++ | + | - |
| NF.01 | Real Time Reporting (o) | o | + | + | ++ | + | + |
| NF.02 | Cost of Technology Deployment (+) | + | o | + | o | + | o |
| NF.07 | Retrofit of Sensors into Existing Homes (+) | ++ | o | o | o | + | + |
| NF.08 | Acceptability of Sensors (++) | - | -- | + | - | o | + |
|  | Rank | 6 | 3 | 1 | 5 | 4 | 2 |

Key {--  1, -  2, o  3, +  4, ++  5}

The three passive solutions of Computer Vision, WiFi, and Infrared achieved similar scores. Device Free Passive localisation-using WiFi was marked down on support for Multiple Targets, as this had not been achieved in the papers reviewed [88]. Computer Vision scores highly on the functional areas but suffers from a lack of acceptability to care users and Public Sector Health Professionals, as cameras are viewed as a significant invasion of privacy.

Infrared Thermopile arrays, cheap low-resolution sensors, which, like Passive Infrared sensors can be retrofitted into existing properties with relative ease, emerged as a well-balanced trade-off between functional and non-functional constraints.  The sensors work without the need for ambient light and therefore can function at night, require no Care User actions, and can be deployed in all areas of the house.

These Thermopile arrays form the basis for the technology used in the rest of this paper.



---

[← Previous](02-Context-and-Requirements.md) · [Contents](../README.md) · [Next →](04-System-Design.md)
