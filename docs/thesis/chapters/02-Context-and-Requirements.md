# Part II: Context and Requirements

Related research questions: -

- What are the key requirements and constraints for Indoor Positioning Systems to track user’s movements around the home?

- What are the key requirements and constraints for Indoor Positioning Systems used to support Health Care Uses cases?

- What is the ideal Indoor Positioning System infrastructure for tracking a person’s movement around the home?

- What is the ideal Home Indoor Positioning System infrastructure to support Health Care?

This part of the paper provides the context and high level requirements analysis for the Indoor Location System developed as part of this project.  The content is based on a small number of interviews held with Health Care Professionals as part of the project supplemented with supporting literature, both general and in the computer science domain. It is structured as follows:

- Context: Provides background information and motivation for general Telecare requirements including:

- Ethical Considerations: Highlights some of the ethical considerations that must be accounted for when deploying a Telecare system.

- Current Use of Telecare for Elder Care: Provides a brief summary of the types of Telecare solutions currently used in the public and private health care sectors and the process for introducing and selecting Telecare.

- Future Trends in Telecare: Provides a summary of changes expected in the Telecare industry over the next 5-10 years.

- Well-Being Contextual Model: Introduces the contextual model used to frame the scope and requirements of 3rd Generation Telecare systems.

- Role of Indoor Positioning Systems: Sets the scope for this project with respect to the broader themes introduced earlier in this part of the paper.

- Key Use Cases: The key Telecare use cases supported by Indoor Positioning Systems are presented.

- High Level Requirements: Provides a summary of the functional and non-functional requirements to be fulfilled by an Indoor Positioning System used to support Telecare.

## Context

As noted in the introductory section, the UK will see a significant rise in the number of people aged 65+ over the next quarter of a century. Of this 65+ age band 76% [3, Ch. 1] of men and women will need some form of care within the rest of their lifetime, and this increasing demand will put additional pressures on the current Social & Health Care systems, which are already struggling to manage the demand placed upon them [3, Sec. Exec Summary]. The changes called for as part of the Reforming Care White Paper [3] involve the provision processes and technologies that will help prevent people from getting to crisis point, and therefore requiring intensive care and support. Access to Assistive Technology is being proposed as a key supplemental measure to support sustained independence and well-being, and with this in mind the UK Government has launched the 3 Million Lives program to accelerate the rollout of Telecare and Telehealth services in the UK over the next 5 years [4].

The following definitions for Telecare and Telehealth have been taken from the 3 Million Lives programme:

> Telehealth – refers to services that use various point-of-care technologies to monitor a patient’s physiological status and health conditions. Typically, it involves electronic sensors or equipment that monitors vital health signs remotely from home or while on the move. Readings are automatically transmitted to an appropriately trained person who can monitor the health vital signs and make decisions about potential interventions in real time, without the patient needing to attend a clinic [4, p. What is Telehealth]

> Telecare - is a service that enables people, especially older and more vulnerable individuals, to live independently and securely in their own home. It includes services that incorporate personal and environmental sensors in the home, and remotely, that enable people to remain safe and independent in their own home for longer. [4, p. What is Telecare]. Telecare systems are further categorised by their general evolution from telephony-based alarms to sophisticated monitoring solutions [5]:

- 1st Generation: Telephony-based social alarm; pendant and pull cord-based remote alarm system; covered by BS8521, which hopes to address interworking of Social Alarms [6].

- 2nd Generation: Adaptive and personalised event driven alarms based on multiple sensors.

- 3rd Generation: Moves focus of telecare away from responding to events into a pro-active monitoring tool which will enable Social Health workers, Care Users, and carers to measure general well being and help determine and optimise any intervention required.

The use of Telecare and Telehealth has been shown to make significant reductions in the number of A&E, Emergency, and Elective admissions as part of the Whole System Demonstrator programme [7], [8].

Age UK estimated as part of its Future of Who Uses Telecare report [8] that there could be as many as 2.5 Million potential users of telecare who live alone and could be considered a core target for Telecare services in the UK today.

### Ethical Considerations

The use of telecare has potential to support the independence and dignity of the elderly, allowing them to remain at home for longer. In addition, benefits have been highlighted for carers (the majority of whom are informal) by reducing concerns about the whereabouts and well-being of the person they care for without them having to be constantly present, which has subsequent benefits of allowing the carer to re-join the labour market and thus contribute to the economy [8].

However, great care needs to be taken to place primacy on the needs and well-being of the care user - a significant body of completed research places special emphasis on managing the risk of injury or death, and thus can be compared to the systems used to manage prisoners or young children [9, p. 2]. Tagging in particular raises great concerns, especially as to be effective for dementia sufferers the tags either need to be emotionally connected, non-removable, or hidden, as the sufferers are prone to remove them and thus render them in-active - thus the motivation for tagging is brought into question and the balance of safety and autonomy needs to be considered [10]–[12].

It is beyond the scope of this paper to address these ethical questions, however the solution proposed is done so based on an awareness of the issues and attempts to balance privacy, autonomy, and safety in a pragmatic way.

### Current Use of Telecare for Elder Care

A variety of 2nd Generation Telecare sensors are currently used in both the private and public social care domains to support the management of risks to posed by the elderly or vulnerable adults to self, others, and property. Sensors offered by Hertfordshire County Council include [13]:

- Fall Detectors

- Passive Infrared movement detectors

- Environmental sensors such as Smoke, Carbon Monoxide, and Flood detectors

- Social Alarm pendants

- Occupancy sensors and pressure mats

- Epilepsy and Enuresis Sensors

- Medication Reminder/Dispensers

Video cameras are occasionally used in the Private sector for personal/community care where the Care User and Family have agreed and the risk assessment carried out suggests it would be a useful intervention.  However, the use of images is generally viewed as an intrusion of privacy and is not currently used by the public sector, although at the time of writing there is an on-going debate about their use by the regulatory body responsible for the quality of Social Care[14].

The use of Telecare in both the Private and Social care sector is based on the Assessment of the Care user’s needs, a Plan which identifies key goals for the user - including, for example, the need to increase independence, the Implementation of which is agreed with the care user - and a continuing Evaluation of the success of the implementation. Thus the Plan to deploy a Telecare package is part of a wider care package, tailored to the specific care user’s needs and goals [15].

### Future Trends in Telecare

Spurred on by the recent government initiatives such as 3 Million Lives, Sethi et al. [16] predict that we should look to the emergence of open standards for the interoperability of IP telecare services and the convergence of technologies in the Telehealth and Telecare field employing household and wearable sensors, resulting in increased service integration and data sharing. These technology trends, spurred on by the emerging Government policies, will allow Telecare services to evolve from the reactive 1st and 2nd Generation services into 3rd Generation pro-active well-being monitoring services.

These 3rd Generation solutions will aim to provide the tools for carers to identify significant changes in the well-being of the care user, with the objective of preventing incidents from occurring rather than responding to them as per existing 1st and 2nd Generation solutions [5].

### Well-Being Contextual Model

In order to deliver 3rd Generation Telecare solutions, a framework for Well-Being needs to be formulated so that key elements can be measured and analysed to provide a representation of the Elder care users’ well-being, which can then be validated against expected results.

The model used in this project is based on the work of Hine et al. for the BT Care in the Community project [5], [17], [18] which includes Person Factors (made up from physical abilities, needs, preferences, goals and motivation), Context Factors (comprised of  the home environment, social network and care provision), and Activities (including bathing, eating, hygiene, sleeping, hobbies commonly known in the social care domain as Activities of Daily Living, and leisure).  These drivers act together to create an experience that determines well-being outcomes.

The focus of the proposed model is on the behavioural elements, which can be monitored and attributed, and it proposes these are important leading indicators for Well-Being.

An example from Hine et al. [17] examines the duration of time spent preparing and eating food and uses it to determine if the Elders’ eating habits were changing over time. A reduction in the time spent preparing food, for example, might indicate a reduction of fresh ingredients and an increased preference for ready-cooked meals – a development that might indicate a change in physical capability or personal goals, and which ultimately reflects upon the care users’ experience of life and their general well-being.

### Role of Indoor Positioning Systems In Telecare Applications

A generic Telecare system is composed of Activity Monitors and Activity Interpreters [18]. The Indoor Positioning System, as part of the Activity Monitor domain, provides location information to the Activity Interpreter, and this information may be supplemented with other environmental sensors and actuators. The data generated can be combined in the Activity Interpreter, along with rules and other context information, to trigger events or determine the activities being completed.

Note: The purpose of this project is not to develop a complete Telecare system, but rather to explore the various technologies and constraints associated with an Indoor Positioning System suitable for use as part of an elder care Telecare package in order to answer the research questions posed in Part I Introduction of this paper.

## Key Use Cases

Indoor Positioning Systems can be used within a Telecare system by providing location information to enable the following use cases to be implemented:

2nd Generation Telecare Use Cases

- UC-1: Triggering reminder messages based on particular contexts, e.g. remembering keys, reminders for appointments when leaving the house, encouragement to stay in the house if the care user is leaving at an in-appropriate time [19], [20].

- UC-2: Generating alerts when a care user has fallen, or has remained stationary for longer than expected [21]

- UC-3: Triggering the activation of lights when a care user starts to moving around at night to help reduce the risk of falls [22]

3rd Generation Telecare Use Cases

- UC-4: Helping clinicians monitor the progress of diseases such as dementia, for example by monitoring wandering patterns in care users [23], [24].

- UC-5: Monitoring Activities of Daily Living, e.g. Preparing Food, Sleeping, Hygiene [5]

- UC-6: Monitoring Social Interaction, e.g. Number of Visitors arriving, Time spent away from home [5]

## High Level Requirements

### Functional Requirements



| ID | F.01 | Reference/Use Case | UC-4, UC-5 |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System must be able to report position with sub-room accuracy, so that it can support identification of wandering patterns and Activities of Daily Living. |  |  |
| Acceptance Criteria | Movement within a room can be identified and tracked for one or more users. |  |  |



| ID | F.02 | Reference/Use Case | Ethical Considerations |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System must be able to report on the position of one or more targets without the need for active participation from the target, so that positioning is constantly available and the system does not make the Care User’s life more complicated. |  |  |
| Acceptance Criteria | The Indoor Positioning System can identify targets without the need for the targets to actively participant in the process by carrying a phone or wearing a tag, etc. |  |  |



| ID | F.03 | Reference/Use Case | UC-2 |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System must be able to identify the position of stationary targets, so that information about targets which are immobile for a defined period of time can be used by the Telecare system to trigger appropriate responses. |  |  |
| Acceptance Criteria | The Indoor Positioning System can identify target position even if the target has been stationary for a prolonged period of time. |  |  |



| ID | F.04 | Reference/Use Case | UC-4, UC-5, UC-6 |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System must be able to track the historical position of a target, so that trends in the movement of targets can be established. |  |  |
| Acceptance Criteria | The historical position of a target must be available to the Telecare platform for further analysis. |  |  |



| ID | F.05 | Reference/Use Case | UC-6 |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System must be able to track multiple targets, so that social interaction of Care Users can be monitored. |  |  |
| Acceptance Criteria | The Indoor Positioning System has the ability to track and provide locations for multiple targets simultaneously. Unique IDs are available for tracked objects. |  |  |



| ID | F.06 | Reference/Use Case | [25] |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System must provide the confidence of any location measurement for a target in its interface, so that the information can be used by the context aware applications in the Telecare stack. |  |  |
| Acceptance Criteria | A measure of the confidence in the position is presented in the Indoor Positioning System interface. |  |  |

### Non Functional Requirements



| ID | NF.01 (Performance) | Reference/Use Case | UC-1, UC-3 |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System must be able to report on the position of one or more targets in real time, so that interaction between targets can be reported. |  |  |
| Acceptance Criteria | The Indoor Positioning System can identify targets’ positions in real time, to enable alerts or actions to be taken by the Telecare System. |  |  |



| ID | NF.02 (Cost) | Reference/Use Case | [26] - Derived |
| --- | --- | --- | --- |
| User Story | The cost of the Indoor Positioning sensors must be low, to allow wide scale adoption by the Public and Private care domains. |  |  |
| Acceptance Criteria | High cost sensors will act as a barrier to the adoption of the Indoor Positioning System’s capabilities in the public and private care domains. The cost of sensors must be minimised. |  |  |



| ID | NF.03 (Operability) | Reference/Use Case | [25] |
| --- | --- | --- | --- |
| User Story | The Indoor Position System should provide location information via standard IP protocols, so that it is possible to connect the Indoor Positioning System to existing or new Telecare platforms with minimal integration costs. |  |  |
| Acceptance Criteria | Information can be collected from the Indoor Positioning System via HTTP. |  |  |



| ID | NF.04 (Operability) | Reference/Use Case | [16], [25] |
| --- | --- | --- | --- |
| User Story | The location of targets should be provided in multiple frames of reference, so that the information can be aligned with other location information and geographic information data sets. |  |  |
| Acceptance Criteria | Information can be collected from the Indoor Positioning System in an open standard for location. |  |  |



| ID | NF.05 (Security) | Reference/Use Case | Derived |
| --- | --- | --- | --- |
| User Story | It should not be possible for unauthorised parties to collect information from the Indoor Positioning System, so that the privacy of the Care User is maintained |  |  |
| Acceptance Criteria | Current and Historic location information is protected from unauthorised access. |  |  |



| ID | NF.06 (Operability) | Reference/Use Case | [25] |
| --- | --- | --- | --- |
| Requirement | The Indoor Positioning System should be capable of fusing location data from multiple sensors, so that location accuracy and precision can be improved. |  |  |
| Acceptance Criteria | The Indoor Positioning System is can be configured to incorporate new sensor data without new code changes. |  |  |



| ID | NF.07 (Operability) | Reference/Use Case | Derived |
| --- | --- | --- | --- |
| Requirement | It should be possible to retrofit the Indoor Positioning System with minimal disruption, so that the solution can be deployed in existing homes. |  |  |
| Acceptance Criteria | The Indoor Positioning System can be mounted in existing buildings without significant alteration, i.e. rewiring, redecoration. |  |  |



| ID | NF.08 (Security) | Reference/Use Case | Derived |
| --- | --- | --- | --- |
| Requirement | The technology should not be intrusive and should be acceptable to the Care User, Family, and Provider to be used within the home, so that wide scale adoption of the Indoor Positioning System is possible. |  |  |
| Acceptance Criteria | The Indoor Positioning Systems’ sensors should be of a form that does not cause distress or concern to the care user. |  |  |



---

[← Previous](01-Introduction.md) · [Contents](../README.md) · [Next →](03-Indoor-Positioning-Technologies.md)
