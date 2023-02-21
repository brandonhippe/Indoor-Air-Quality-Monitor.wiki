<h2>Executive Summary</h2>

<p>Air quality is very important for safe working conditions. There should be a monitoring system for environmental risks and air pollutants such as CO2 and fine particulate matter (PM2.5), as well as ventilation rates. This can be similar to smoke detectors. This team’s goal is to build a device to monitor elevated or dangerous quantities of these pollutants using as many commercial off-shelf components as possible. The aim is to create 3 to 10 wireless, battery powered initial prototypes that have at least one year life span.</p>

<h2>Background</h2>

<p>The team wants to make it easy to continuously monitor an indoor environment, and report data back to a host. The aim is to make it easy by making cheap, reliable devices that don't need recharging for a long time. Three features of indoor air are expected to be monitored: 2.5 μm particle count or PM2.5, carbon dioxide (CO2) concentration, and ventilation air speed.</p>

<p>Regarding CO2, statistically significant decrements occurred in cognitive performance
(decision making, problem resolution) starting at 1000 ppm. It is also a
good proxy for ventilation; high CO2 levels mean the room is poorly ventilated, which increases
the risk of passing airborne diseases such as COVID.</p>

<p>Regarding PM2.5, the WHO recommends an upper limit of 5 µg/m3 (microgram per cubic
meter) average annually and 15 µg/m3 average over a 24 hour period . </p>

<p>An air speed sensor, or anemometer, can help us calculate how much air is flowing into or out of
a room and help understand why CO2 and/or PM2.5 is high. </p>

<p>The system will be based on components past capstone teams have successfully incorporated
such as the TI MSP430 (including super low-power sleep modes). In this iteration, a goal is to
replace the closed-source proprietary SmartMesh IP wireless system with the OpenWSN open-source wireless networking system.</p>

<p>This project is sponsored by the Wireless Environmental Sensor Technologies (WEST) Lab in the Electrical and Computer Engineering Department at Portland State, run by Dr. David Burnett. The project’s faculty advisor is Dr. John Acken.</p>

<h2>Project Overview</h2>

<p>From project description document:</p>
<br>
<p>Produce a fully wireless sensor data logger incorporating as many open-source components as
possible and able to be produced at a very low cost. A particular goal of this project is very low
power performance: sensors, communication system, and the microcontroller should be in as
low a power state as much as possible when not in use such that batteries need to be changed, at most, annually. (The lifetime of a smoke detector would be even better!) </p>
<p>Data should be temporarily logged locally and wirelessly communicated to base station(s) as appropriate. A stretch goal includes a visualization dashboard to present the logged data graphically for at-a-glance use. The device should be mechanically integrated into as small a
form-factor as is practical and contained in a robust housing appropriate for indoor
Environments.</p>

<p>The team anticipates the project consisting of two phases:</p>

<p>Phase 1: Select, implement, and assess performance of sensors. In particular this includes
energy consumption characterization, and investigation of whether sensors can be put into deep
sleep mode between use. If their deep sleep mode is deemed not low-power enough, the team will investigate whether they are tolerant to total power disconnect (via, e.g., MOSFET switches)
when not in use. In other words, does it save enough energy to totally disconnect the sensors?</p>

<p>Phase 2: Make it wireless. Incorporate sensor implementations into a complete system that
periodically wakes up, takes measurements, transmits them wirelessly, and goes back to sleep.
This phase will include overall system energy profiling to determine how much battery power will
be required for at least 1 year of operation.</p>

<h2>Product Design Specification</h2>
<h3>Concept of Operation / User stories</h3>

<p>For use, the user should be able to place many sensor systems throughout the environment they want to monitor. The systems should be able to automatically sense their surroundings and communicate their measurements between sensor systems and a central monitoring/data collection system. The sensor systems should be able to be set up and forgotten, requiring little maintenance such as battery charging, for ideally around a year.</p>


<h3>Stakeholders</h3>

<ul>
<li>Industry Sponsor : Dr. David Burnett (Principle Investigator of WEST Lab at Portland State)</li>
<li>Faculty Advisor: Dr. John Acken</li>
<li>Engineers: Adam Dezay, Manuel Garcia, Brandon Hippe, Mercedes Newton </li>
<li>Customer: Any business in need of monitoring changing air quality conditions and their employees.</li>
</ul>

4.3 Requirements

The sensor system must:
<ul>
<li>Sense PM2.5, CO2 often enough and accurately enough to ascertain indoor air quality relevant to occupants</li>
<li>Include at least one node capable of sensing airspeed</li>
<li>Maximize its battery life for sustained operation</li>
<li>Locally store its measurement data</li>
<li>Use as many commercial off-shelf components as possible</li>
<li>Have an enclosure</li>
<li>Wirelessly share its measurement data with a central monitoring system with communication range of at least 10 meters</li>
<li>Utilize SmartMesh IP </li>
<li>Have 3 iterations that cost no more than $1,000 total</li>
</ul>

The sensor system should:
<ul>
<li>Include capability for any node to sense airspeed</li>
<li>Have a battery life of at least 1 year </li>
<li>Be open-source to the extent possible when using commercial off-the-shelf components</li>
<li>Upgrade SmartMesh IP to Utilize a low-power Wireless Sensor Network (WSN) system like OpenWSN </li>
<li>Utilize Texas Instruments MSP430/432 class microcontroller unit</li>
<li>Have 10 iterations that cost no more than $3,000 total</li>
<li>Utilize 18560 lithium ion battery cell/s</li>
</ul>

The sensor system may:
<ul>
<li>Incorporate a single 18650 battery</li>
<li>Monitor other environmental conditions such as temperature and humidity</li>
<li>Include self-configuration capability to detect which sensors are connected and adjust sampling rates accordingly</li>
<li>Be usable outdoors</li>
<li>Include a visualization dashboard to monitor the data graphically</li>
<li>Be able to incorporate many more (>10) sensor modules</li>
<li>Match lifetime of a fire detector (~10 years)</li>
</ul>

<h3>Deliverables</h3>
<ul>
<li>Complete documentation</li>
<li>Project proposal</li>
<li>Weekly Progress Reports</li>
<li>Final report</li>
<li>ECE Capstone Poster Session poster</li>
<li>Summary project report in the style of an IEEE conference paper as linked to in the "Manuscript Template" section of this page: https://ieee-sensors.org/sensors-letters/</li>
<li>Bill of materials</li>
<li>System schematic & functional diagram</li>
<li>Design files for any custom mechanical components or PCBs</li>
<li>Source code</li>
<li>Operation guide</li>
<li>Demonstration hardware</li>
<li>Three to ten sensor system prototypes</li>
</ul>
<p>These deliverables will be shared via Canvas assignment portal if available, otherwise it will be shared with Sponsor and Advisor via email. A combination Google Drive folder and Github repository will also be maintained to have all of the aforementioned documentation.</p>

<h3>Initial Product Design</h3>

<p>There are a few other open source air quality monitoring systems that already exist, such as EnviroMonitor and AirGradient. Our system will be unique in that it is intended to be used as a network of sensor nodes each operating with long battery life.</p>

<p>The Team's design takes inspiration from smoke detectors. The goal is that each sensor node will be a small, self-contained unit that can be placed somewhere, set up, and then essentially forgotten. The team will design a custom PCB to handle connections between the MCU, sensors, and battery components inside of the node, and all the components will be housed in a custom designed 3d printable enclosure. </p>

The hardware components will include:
<ul>
<li>Texas Instruments MSP430/432 class microcontroller unit (MCU)</li>
<li>2.5 μm fine particulate matter (PM2.5) sensor</li>
<li>CO2 sensor (Or equivalent CO2 sensor)</li>
<li>Optional anemometer</li>
<li>Custom PCB</li>
<li>18650 Lithium Ion Battery Cell(s)</li>
</ul>

<p>Code for the nodes will be developed using Energia IDE/Code Composer Studio. For the host system, code will be based on the work of the 2022 Capstone team, who developed their host software in Python.</p>
The L1 Block Diagram for the nodes and for the sensor network are as follows:
<p align="center">
<img src="https://github.com/brandonhippe/412AirQualityCapstone/blob/main/Images/L1diagram.jpg" alt="L1"  width="500" height="500"> 
</p>
<br>
<p align="center">
<img align="center" src="https://github.com/brandonhippe/412AirQualityCapstone/blob/main/Images/L1diagramP2.jpg" alt="L1P2"  width="500" height="500"> 
<br>
</p>
<p align="center">[Diagram: L1 Block Diagram]</p>


<p>The team has done some initial research and estimations into power consumption versus sampling rate for each of the researched components. Below are three graphs showing this data, one for each type of sensor. The dotted red line on each graph represents the average power consumption of each sensor to obtain 1 year battery life on a single 18650 Lithium Ion battery cell.</p>



<p>The team has also completed some estimates about whole system battery life for potentially viable sensor configurations. Information on these configurations is available in section 6.1. The only sensors included in this summary are the ones that reach low enough power consumption at any point in the above graphs. Each sensor also has a different sampling rate, which is noted in the information. The configurations are sorted by lowest average power consumption per sampling rate (i.e., lower power consumption is better and sampling more frequently is better).</p>

<p>From these calculations, it should be feasible to reach 1 year battery life, given enough batteries and/or low enough sampling rates.</p>

<p align="center">
<img align="center" src="https://github.com/brandonhippe/412AirQualityCapstone/blob/main/Images/Power_Consumption_vs_Sampling_Rate.png" alt="L1P2"  width="500" height="500"> 
<br>
</p>
<p align="center">[Diagram: Power Consumption Vs. sampling rate ]</p>


<p>For the duration of the project, the team is going to be performing cost-benefit analysis on several aspects of our product to determine tradeoffs in battery life as compared to project quality. The first aspect that the team is weighing that has a major impact on our project's battery life is the system’s wake up rate to pull data from our sensors. The team plans on continuing to graph and analyze this data in order to find a comfortable balance. The second important tradeoff is power consumption with respect to the quality of our sensor, where some lower quality sensors project a better energy profile, but trade off accuracy or extra features. The team will be in constant communication with Professor Burnett in order to make sure any decisions made in these respects still align with our project's goals.</p>

<h3>Verification plans</h3>

<p>To test our project, the team is planning to run a 24-hour test run on our initial batch of 3-4 nodes, and then again later on our final batch. During these tests, which will take place during week 10 of spring quarter, the team hopes to see the data being collected, logged, and transmitted correctly. The team also will be monitoring the power consumption of each node using EnergyTrace. Testing for 24 hours should give us a good sanity check that our design should be able to run continuously for long periods of time, both from a maintenance and battery life standpoint. This test is planned to take place in the WEST Lab in FAB 60-24.</p>

<h2>Project Management Plan</h2>
<h3>Timeline, with milestones</h3>

<p align="center">
<img align="center" src="https://github.com/brandonhippe/412AirQualityCapstone/blob/main/Images/wintertimeline.jpg" alt="L1P2"  width="500" height="500"> 
<br>
</p>
<p align="center">[Timelines of project - Winter]</p>


<p align="center">
<img align="center" src="https://github.com/brandonhippe/412AirQualityCapstone/blob/main/Images/springtimeline.jpg" alt="L1P2"  width="500" height="500"> 
<br>
</p>
<p align="center">[Timeline of Project - Spring]</p>


[Full Excel of Gantt Chart](https://github.com/brhttps://github.com/brandonhippe/412AirQualityCapstone/blob/main/Documentation/412_GanttChart.xlsxandonhippe/412AirQualityCapstone/blob/main/Documentation/412_GanttChart.xlsx)

<h3>Budget and Resources</h3>

<p>To start, the budget for this project will be $1000 with the goal of building 3-4 prototype nodes. From there, The total estimate is a cost of $300 per node, with a goal of building 10 nodes for $3000. </p>

<p>The team will be utilizing several spaces on the Portland State University campus including but not limited to: the EPL (Electronics Prototyping Lab) for 3D printing and project assembly, Dr Burnett's research lab for meetings and project assembly, locker space in the Engineering building for project storage, and the third floor lobby of the Fariborz Maseeh Hall building for in person planning/documentation meetings. The team will also utilize Zoom for meetings with our industry sponsor and our faculty advisor. For communication platforms, the team will be using email to communicate with Dr Burnett and Dr Acken, and group communication will be completed via text messages, Discord, and Trello to ensure completion of projects. The team will also use Github as our version control system, with a group Google Drive to share other miscellaneous items. </p>

<h3>Intellectual Property Discussion</h3>

<p>This sensor system is intended to be open source. The design, including code, schematics, guides, and other necessary design files, will be protected under the GNU General Public License v3.0, and will be freely available on the project’s github repository.</p>

<h3>Team and development process<h3>


Team Members and Skills/Project Interests:
<ul>
<li>Adam Dezay: Documentation, Github, Wiki, Soldering, Gantt Chart, CO2 sensor prototyping.</li>
<li>Manuel Garcia: KiCad Schematic & Board Layout, Programming, Web Development, General Hardware/Software Hacking, FreeCad, SmartMesh Prototyping</li>
<li>Brandon Hippe: Coding, Sensor implementation, wireless networking implementation, 3D printing, GUI development in Python and MATLAB, Anemometer prototyping, point of contact with sponsor</li>
<li>Mercedes Newton: Team captain, Weekly report leader, 3D printing, documentation, soldering, hardware implementation, power calculations, PM2.5 sensor prototyping, private consulting.</li>

<p>The team will be utilizing collaboration tools such as Trello, Github, Google Drive and Zoom. Our point person for communicating with our industry sponsor and advisor is Brandon Hippe, and our team leader is Mercedes Newton.</p>