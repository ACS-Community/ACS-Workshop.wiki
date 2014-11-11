## Definition
The ACS Workshop course is a hands-on tutorial that is developed in a distributed manner by a number of teams, and integrated by the end of the event. Its main characteristics are:
* Practical hands-on course
* Short theory presentations and long group exercise sessions
* 3-5 days
* 3-8 development teams of 2-3 participants each
* Well defined project, component interfaces and goals.

## Course Units
Each course instance is customizable. The units that are usually covered are listed below. Advanced topics (_in cursive_) are optional.

* CORBA Basics
 * Language transparency
 * Component/Container Model
 * Component lifecycle management
 * Manager and Services
* ACS Overview
 * Main services and features
* Software Engineering
 * Project lifecycle
 * Environment setup
 * Version control
 * Continuous integration
* Testing
 * Test-driven development
 * xUnit testing
 * ACS testing environment
* System Deployment
 * Configuration Database (CDB)
 * Distributed deployment
 * ACS Daemons
 * Relational DB deployments
* _Characteristic components_
 * _BACI properties_
 * _DevIOs_
* Component IDL simulation
* Notification Channel
* Logging System
* Error handling
* _Alarm System_
* _Thread handling_
* Component implementation guidelines
 * C++ examples
 * Java examples
 * Python examples
* Tools
 * Command line
 * GUIs

## Project milestones
Incremental milestones are distributed throughout the length of the course.

* Start/stop ACS and example component
* Development environment creation
* Test CDB creation with simulated component(s)
* Empty component implementation
* xUnit test implementation
* Component functionality implementation (simulated component interactions)
* Addition of advanced features (error handling, BACI properties, etc.)
* System integration (guided by ITS)

## Technical requirements
The following are basic technical requirements for the course.

* Workstations with ACS Community VM (VirtualBox/VmWare)
* ITS server with ACS Community VM
 * Version control server (git by default)
 * Continuous integration server (Jenkins by default)
 * Connected to projector (slides, code examples, status display)
* Common private network (router, switch)
