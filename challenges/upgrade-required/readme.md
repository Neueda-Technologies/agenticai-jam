# Upgrade Required

## Introduction

This folder contains a Java Spring Boot application that was last updated in 2021. The version of Java currently in use is outdated, and the version of SpringBoot is similarly outdated.

This application needs to be upgraded to the latest versions of both Java and SpringBoot. It also is configured to use a MySQL database - this is not considered suitable for production use within the company and needs to be changed to PostgreSQL/

## The Challenge

The Java SpringBoot application is a basic REST API. It connects to a MySQL database. The SQL script for the database is in the `sql` folder. You will not be able to run the application in its current state. Even when it is upgraded, you will not be able to run it unless you have access to a PostgreSQL database, but you can ensure that the applicaiton will build and compile to a Jar file.

Note that the upgrade process is not as simple as changing a few entries in the pom.xml file! Having said that, you will not need to make many code changes, and the upgrade process should be relatively straightforward. If it is getting messy, you are probably on the wrong track.

## Points
400 points

## Mark Scheme
300 points - you have successfully upgraded the application and addressed all the areas of the code that require updating

100 points - you can explain to your instructor to their satisfaction what needed to be done in order to update the application