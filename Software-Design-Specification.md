# SDS - Software Design Specification
## Introduction
The purpose of SDS document is to specify and explain our design and architecture. This document will be used as a baseline for moving forward into implementation,
The document will specify our:
1. [Goals](https://github.com/itaigabai/lifeStories/wiki/Software-Design-Specification/#goals)
2. [Design decisions](https://github.com/itaigabai/lifeStories/wiki/Software-Design-Specification/#design-decisions)
3. [Use Cases](https://github.com/itaigabai/lifeStories/wiki/Software-Design-Specification/#use-cases)
4. [Class diagrams](https://github.com/itaigabai/lifeStories/wiki/Software-Design-Specification/#class-diagrams)
5. [App Wireframes](https://github.com/itaigabai/lifeStories/wiki/Software-Design-Specification/#App-Wireframes)
6. [System's architecture](https://github.com/itaigabai/lifeStories/wiki/Software-Design-Specification#systems-architecture)
7. [Risk analysis](https://github.com/itaigabai/lifeStories/wiki/Software-Design-Specification/#Risk-analysis)

***

## Goals

* Help us divide the tasks between our team members.
* Preparing for the realization of our product.
* A baseline for the first mile implementation.
* Ensure our program specification is correct and prevent as possible future bugs.
* Order the application structure to simplify the code that would be written.
* Assure the software design molecularity.
* Showing the internal architecture planned for the application.



## Design decisions

Our main goal is implement a platform on Wix which will help Sipurei Haim charity volunteers to draw a family tree for veteran citizens embedded on Wix.

* Our website will be hosted at Wix including both Front-end and Back-end.
* We will use Wix JavaScript code and adopt their platform for designing the website.
* There will be 2 schemes in the DB - Users and a family_tree.
* Each volunteer can signup/login with given user name and password.
* Admin is responsible for users, can remove trees and users from DB.



## Use Cases

### Use Case Diagram
![a](https://user-images.githubusercontent.com/26512473/57577222-2c078300-747b-11e9-9011-819c81c4622d.jpg)

### Use Case Table

| Use Case  | Description |
| ------------- | ------------- |
| 1  | d1  |
| 2  | d2  |


## Modules 
* There will be a Module for Person which will describe the person's:
   1- First Name
   2- Last Name
   3- Birth Of date
   4- Birth of Death (not most)
   5- Gender
   6- Family Tree Name

## System's architecture
* A dynamic category page will fetch all trees names and show them on table with the following columns:
1- Family Tree Name
2- Last updated by
3- Last updated date
4- Button which redirects to a page which shows the tree 

* A dynamic page which will show each tree separately.


## Risk analysis

| Priority  | Risk Code | Prob | Description | Possible Impact | Mitigation Plan / Contingency Plan | Owner |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1  | 1  | 30%  | d1  | d1  | d1  | d1  |
| 2  | 2  | 20%  | d2  | d2  | d1  | d1  |
| 3  | 2  | 50%  | Competing with implementation on existing site that developed and maintained at Wix.com | d3  | d1  | d1  |
| 4  | 3  | 40%  | d4  | d4  | d1  | d1  |
| 5  | 3  | 60%  | d5  | d5  | d1  | d1  |
| 6  | 4  | 70%  | d6  | d6  | d1  | d1  |