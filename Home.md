2018/12/05

RestUI is a REST client written in JavaFX usable on desktop.
It is multi platform (Windows, Linux, MAC)

![RestUI](https://github.com/omathe/RestUI/blob/master/RestUI.png)

# Features

## Project
A project contains the web services. It has a name.
The project is saved into two files :
* The structure file which contains the web service specifications `<project-name>.xml`
* The exchanges file which contains exchanges done by the user `<project-name>-exchanges.xml`

## Endpoint
An endpoint defines a web service. It consists of :
* A path
* A HTTP method : {GET, POST, PUT, PATCH, DELETE}
* The request parameters
* The response parameters

## Specification and execution modes
The specification mode allows to define a endpoint (method, request parameters).

The execution mode allows to overload the specifications or to add new request parameters.

## Executing a web service
To execute a web service you must be in execution mode.

When the web service is executed, the response parameters are filled, and an exchange in produced with a date, a status and a duration.
