<div align = center>

### This wiki-page consists of the full list of requirements for the system and their respective issues.

</div>

# Functional Requirements
- The system shall count the number of people in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/1

- The system shall measure the temperature in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/3

- The system shall measure the humidity level in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/6

- The system shall measure the decibel level in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/11

- The system shall display the current amount of people in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/8 https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/9

- The system shall display the current temperature in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/4

- The system shall display the humidity in the room. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/18

- The system shall allow the user to set a maximum of people in the room https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/14

- The system shall give an alert if the maximum of people is exceeded https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/16 https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/17

- The system shall allow the user to set an acceptable range of temperatures https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/13

- The system shall give an alert if the temperature is above the acceptable https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/19

- The system shall allow the user to set an acceptable level of humidity https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/12

- The system shall give an alert if the acceptable level of humidity is exceeded. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/7

- The system shall allow the user to set an acceptable level of loudness. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/15

- The system shall give an alert if the acceptable level of loudness is exceeded. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/5

- The system shall give an alert if it loses connection. https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/2 https://git.chalmers.se/courses/dit113/2023/group-6/group-6/-/issues/10

# Constraints 
- The system will have the WIO terminal communicate with an application through a broker.

- The system will not work if the connection to the WIO terminal is lost.

- The system should be done before the 24th of May 2023.

# Non-Functional Requirements
- The graphical user interface should be easy to navigate for 90% of users; it should have a clear color scheme, readable text, etc.

# Domain Assumptions
- We assume that the device will be placed in a room with a Wi-Fi connection.

# User Stories

- As a user, I want to be able to manually increase or decrease the amount of people allowed in the room, so that I can adjust it in case of faulty detections. #21 