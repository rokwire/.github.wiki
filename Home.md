# Welcome to the Rokwire wiki!
Rokwire is a mobile-first ecosystem composed of [applications](#applications), [microservices](#services), and [libraries](#libraries). 

## Getting Started
Check out the resources below to get started as a Rokwire developer!
	
### Languages/Tools
Below are the tutorials for the languages and tools that you will need to set up your local development environment.

* Front-end:
  * Getting Started with Flutter: https://docs.flutter.dev/get-started/install
* Back-end:
  * Tour of Go: https://go.dev/tour/welcome/1
  * Getting started with MongoDB: https://www.mongodb.com/docs/manual/tutorial/getting-started/
  * OpenAPI 3 Spec: https://swagger.io/specification/
	
### Workflows/Conventions
T0 understand the process of contributing to Rokwire, check out the following documentation.
* [CONTRIBUTING](https://github.com/rokwire/core-building-block/blob/develop/CONTRIBUTING.md)
* [CONVENTIONS](https://github.com/rokwire/core-building-block/blob/develop/CONVENTIONS.md)
* [CODE_OF_CONDUCT](https://github.com/rokwire/core-building-block/blob/develop/CODE_OF_CONDUCT.md)
* [detect-secrets](https://github.com/rokwire/core-building-block#secret-detection)

## Applications
The applications built on the Rokwire platform are primarily mobile apps used by the University community. They are built using [Flutter](https://flutter.dev/), a cross-platform development tool. 

Visit the links below to learn more about each of the applications:
* [Illinois App](https://github.com/rokwire/illinois-app/wiki) - The official mobile app of the University of Illinois at Urbana-Champaign, providing University community members with access to all the features and information they need to navigate campus
* [Safer Illinois](https://github.com/rokwire/safer-illinois-app) - The official COVID-19 management app of the University of Illinois at Urbana-Champaign, providing tools and resources to help keep the campus community healthy and safe

## Services
The Rokwire platform is composed of both internally maintained [Building Blocks](#building-blocks) and external, third-party services. 

### Building Blocks
The Building Blocks are the services which enable the fundamental features of the Rokwire platform. They are all first-party services developed and maintained within the Rokwire open-source. They are primarily written in [Go](https://go.dev/), however some are written in [Python](https://www.python.org/) as well.

Visit the links below to learn more about each of the Building Blocks:
* [Core Building Block](https://github.com/rokwire/core-building-block/wiki) - The central service responsible for managing the core data elements of the Rokwire ecosystem including users, authentication, authorization, applications, organizations, and client configurations
* [Groups Building Block](https://github.com/rokwire/groups-building-block/wiki) - Allows users to create groups with each other and interact through forum posts, events, and polls
* [Notifications Building Block](https://github.com/rokwire/notifications-building-block/wiki) - Manages user notifications delivered through push notifications, emails, and in-app inboxes
* [Polls Building Block](https://github.com/rokwire/polls-building-block/wiki) - Allows users to create polls for other users to vote on
* [Sports Building Block](https://github.com/rokwire/sports-building-block/wiki) - Manages information about athletics teams and events
* [Events Building Block](https://github.com/rokwire/rokwire-building-blocks-api/tree/develop/eventservice) - Manages data about events occurring on campus
* [Content Building Block](https://github.com/rokwire/content-building-block/wiki) - Manages content to be displayed in client applications
* [Rewards Building Block](https://github.com/rokwire/rewards-building-block/wiki) - Manages reward transactions and inventory
* [Wellness Building Block](https://github.com/rokwire/wellness-building-block/wiki) - Manages user wellness data including [Wellness Ring](https://github.com/rokwire/wellness-building-block/wiki#wellness-rings) progress and [Todo Lists](https://github.com/rokwire/wellness-building-block/wiki#todo-lists)
* [LMS Building Block](https://github.com/rokwire/lms-building-block/wiki) - Provides access to integrated Learning Management Systems
* [Transportation Building Block](https://github.com/rokwire/transportation-building-block/wiki) - Manages transportation data including bus passes and campus parking
* [Gateway Building Block](https://github.com/rokwire/gateway-building-block/wiki) - Provides a proxy for Rokwire clients to access various external systems

## Libraries
Libraries provide functionality that is shared across code bases. This helps to reduce repeated code, ensures consistency across projects, and improves security.

### Application Libraries
Application Libraries provide standard UI components, data models, service integrations, and utilities that are used across Rokwire client [applications](#applications).

Visit the links below to learn more about each of the application libraries:
* [Rokwire Flutter Plugin](https://github.com/rokwire/app-flutter-plugin/wiki) - Library including standard UI components and services for Rokwire apps

### Service Libraries
Service Libraries provide standard integrations, data models, and utilities that are used across Rokwire [services](#services).

Visit the links below to learn more about each of the service libraries:
* [Core Auth Library](https://github.com/rokwire/core-auth-library-go) - Library for request authorization using the [Core Building Block](https://github.com/rokwire/core-building-block/wiki) services
* [Logging Library](https://github.com/rokwire/logging-library-go) - Library for standard logging and error handling

### Templates
The following template repositories available to help quickly create a new application.

* Mobile Client: https://github.com/rokwire/app-template-flutter
* Building Block: https://github.com/rokwire/building-block-template-go
