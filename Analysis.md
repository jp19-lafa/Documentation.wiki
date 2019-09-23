# Analysis

## The Issue

At this point, traditional agriculture takes up a lot of resources. A large area is required. Crops require a lot of water and are sensitive to bugs and diseases. This is why we use insecticides that aren't good for the environment and public health. The climate is also unpredictable and can cause a bad yield. Besides this, it takes a long time to grow traditional crops and is very labor-intensive.
When watering plants, it's easy to accidentally give too much water. As a result, the soil will become flooded and this will deprive the roots of the plants of oxygen. When the soil receives too little water it may cause it to become hydrophobic and prevent them from reabsorbing water.

## Mindmap

![Mindmap][mindmap]

## Description

FarmLab is a project consisting of 5 people where each team member has his function.

For the construction of the structure, we have a Technical Lead Mechanical that is responsible for the design of many different components and the complete structure of the farm.

The Technical Lead Sensor takes care of choosing to be used sensors and how they will be used within the automated farm.

When there are sensors, there will be something to be controlled. For this, we have a Technical Lead Actuators that will manage all controllable parts such as pumps and lights.

Because this is a fully automated project we will be collecting data that we want to present to the user. This will be done via a web platform where our Technical Lead Web platform will create a portal/ dashboard where we will display the values of sensors, the current state of actuators and the camera.

Because we are working with many different parts that need to work together so we can reach a whole. This is the job of the Technical Lead Integration.

To bring this project to a happy conclusion each team needs a Team Leader. In this project, we will be making use of Scrum for continuous development to the result.
The Team Leader will make sure that the team is on top of the situation of every part of development on the project. He will also take care of planning meetings so we discuss our progress with user stories in each sprint and encourage the team.

### Hydroponics

Our goal is to fully automate the cultivation of plants with hydroponics.

Hydroponics is the cultivation of plants without the need for soil. The plants are suspended with the roots hanging freely in water with the necessary nutrients.

If you give plants the right nutrients when they need it and in the right amounts the result is a healthy plant. Because the nutrients are carried by only the water, it makes it a lot easier for the plants to absorb. In traditional agriculture, the plants have a more difficult time having to pull the nutrients from the ground where there might not even enough. Normally fertilizer is used but because it's not possible to give the correct amount multiple times for each crop too much is used which is expensive and bad for the soil.

Hydroponics increases revenue because it's possible to have higher profits of healthy plants that grow faster and better than average.

It's necessary to keep the pH-level of your growing medium in check. In hydroponics, this is the water. If the pH-level is not at the right level it will inhibit the plants' ability to absorb nutrients. The measuring and regulating of the pH-level is difficult and takes up a lot of time.

### Improvements

At the start of our project, we have decided the roles of the team so everybody as a task they can focus on and gather information. After that, we started analyzing the project. First, we looked up more information about hydroponics and what the project is all about. Furthermore, we brainstormed so everybody could throw in ideas to get a sense of how we are going to tackle the project. To get an overview of the different parts and functions we made a mindmap with everything that needs to happen.

When analyzing for software and hardware we made schematics where we clarified the different parts.
* A hardware block diagram so we know how each part communicates with each other and what protocol is used
* For the communication between different parts of FarmLab we created a Node Connection Diagram
* A schematic that displays the architecture of the web platform and the services it uses

### Our vision

FarmLab is a way of cultivating plants using hydroponics. It's a fully automated system so you can enjoy the produce and the advantages that you gain with little effort required.

You can grow different kinds of plants that use the same nutrients in a single module. If you want more different kinds of plants you can daisy-chain multiple modules together. Every module has its controller that will communicate with each other.
On the controllers, you will be able to see the values of all sensors and the state of every actuator. The actuators can be controlled from the controller or the web platform.

## Relevant information

### Scrum

Scrum is a base (framework) to efficiently develop a product.
A scrum team consists of a:

* Scrum master
* Product owner
* Stakeholders
* Developers team

With scrum, we make user stories so we can imagine ourselves in place of the end-user. With those user stories, we will approach our customers who can expand these stories with other functionality that they would like to see in the end product.

Each user story will be assigned an estimated time, a calculated estimate for how long it will take to implement that story into the product. When all of the stories have been given an estimate we will decide at what speed we want the project to be completed. When we divide the sum of all estimates and divide this number by the wished amount of progress we know how much stories to do each sprint.

A sprint consists of different user stories. Every sprint consists of around the same amount of points and lasts between 2 and 4 weeks. After completing a sprint we will go back to the customer and discuss the progress and possible changes. Following we will continue with the next sprint.

## Raspberry Pi

The Raspberry is a low-cost computer of which the hardware has been designed as a single-board computer and/or an embedded platform. The embedded part of the Raspberry Pi is the General Purpose Input/ Output pins or GPIO pins. Because of these pins, it has a lot of capabilities.

It has communication protocols such as I²C and SPI. It's pretty small with a fair amount of computing power. The storage medium is an SD-card. Further, there are sile graphical possibilities but these are limited compared to a pc. The operating system is Linux.

## Hardware Analysis

### Hardware Block diagram

![Hardware Blockdiagram][hardwareblock]

### Node Connection Diagram

#### Network topology

![Unreliable network topology][networktopology]

#### Node block Diagram

![Unreliable node block diagram][nodeblockdiagram]

#### Controllers

[Go to Controllers Analysis](../analysis/hardware/Controllers.md)

#### Sensors

[Go to Sensor Analysis](../analysis/hardware/Sensors.md)

#### Actuators

[Go to Actuator Analysis](../analysis/hardware/Actuators.md)

#### Communication

[Go to Communication Analysis](../analysis/hardware/Communication.md)

#### Structure

[Go to Structure Analysis](../analysis/hardware/Structure.md)

## Software Analyse

### Web Platform Architectuur

![Hardware Blockdiagram][webplatform]

#### Flowchart per device

[Go to Flowchart Analysis](../analysis/software/Flowcharts.md)

#### Data & Data Storage

[Go to Data Analysis](../analysis/software/Data.md)

#### Web Platform

[Go to Platform Analysis](../analysis/software/Platform.md)

#### Computer Vision

[Go to Computer Vision Analysis](../analysis/software/Vision.md)

### State diagram

![Mindmap][statediagram]

## User stories en Engineering Tasks

[User Stories op Jira](https://jira.ap.be/projects/LF/summary)


[mindmap]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/general/mindmap.png
[hardwareblock]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/general/hardware_blockdiagram.png
[nodeblockdiagram]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/web/node_unreliable.png
[networktopology]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/web/unreliable_node_topology.png
[webplatform]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/web/webplatform_blockdiagram.png
[statediagram]: https://raw.githubusercontent.com/jp19-lafa/Documentation/master/images/general/state_diagram.png