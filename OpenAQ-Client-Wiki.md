# Introduction

The OpenAQ Client is designed to consume the endpoints of https://docs.openaq.org/#api-Cities. The purpose is to be able to send different parameters to the API, and display the air quality results for a given city. It has been built using Java 8, Spring Boot with Spring Web and Thymeleaf, the approach utilises Spring's RestTemplate and Gson to convert the response from json.

## Prerequisites

Java 8 (or later) JDK 

## Scope and Approach

As the primary requirement was to display the air quality results for a given city, the /latest endpoint was used in order to get the data as this allowed for limiting the results by city. The other requirement of being able to send different parameters has also been implemented, the scope was narrowed down to the sort and limit parameters, however the application could be easily extended to utilise the other optional parameters. The following point:

> Potential features the client could be extended to include for example, storing of requests and replaying them

was detailed, this has not been implemented as the use of 'could be' led me to believe that this is more for reiterating the need for the app to be extensible , however the application has been built with this in mind and requests are passed from the front end as a Request object which could be stored based upon the requirement(for example within the session or if a user system was introduced maybe stored in a db).

Please bear in mind that the requirements highlighted that the client is intended to be a prototype and not feature complete and the approach reflects that. 

## Structure

The Client itself is fairly straight forward consisting of:

* A Service (LatestAirQualityService) which is intended for dealing with calls to the OpenAQ API, this has an implementation that uses 2 helper classes:

* * A RestClient with a Spring RestTemplate implementation that handles the actual calls to the API
* * A JsonConverter with a Gson implementation to handle the conversion of the response from the API from json to the model objects

Note: there is a private method called buildPath which uses UriComponentsBuilder provided from Spring Web which should ideally be moved out of the service to somewhere more relevant to follow the Single Responsibility Principle, however I opted for leaving it there to focus on other parts of the application. 

* Model Objects, these can be found in the service -> result package and represent the data that is returned from the Latest API. I opted for using a generic wrapper class called ResultWrapper as this would allow for future calls the other APIs to follow the same structure, it was also to aid with the structure of the returned json, example below:

`{
    "meta": {
        ...
    },
    "results": [
        {...}
]
}`

* A Controller and html (using Thymeleaf and bootstrap), very simplified as the focus on the functionality of the backend and only serves the purpose of providing a way of interacting with the API that is user friendly.

## Running the Client

I have included a pre-built jar in the root directory of the git repo (openaq-client-0.0.1-SNAPSHOT.jar) alternatively follow these instructions for building and running the application:

In order to run the client, build the application (ensure that your environment is set up to use Java 8 and run maven command 'mvn clean package' either in the root directory if using commandline or from within your chosen IDE).

Once built you can either use you IDE to run the app (if it has spring integration e.g. Intellij Ulitimate edition) or you can run the jar using the following command java -jar openaq-client-0.0.1-SNAPSHOT.jar

When the app has begun running, go to localhost:8080/cities in a browser. The following screen should display:

![](https://github.com/grubb926/openaq-client/blob/master/src/main/resources/Capture.JPG)

Enter a valid city (bear in mind that the api will expect an exact match, I had added functionality to trim and proper case the incoming String, however that rule only applied to GB city names that the API accepted so it was removed).

Some example valid city names:

London

Manchester

Liverpool

Yorkshire

WASHINGTON

Allentown-Bethlehem-Easton

衢州市





