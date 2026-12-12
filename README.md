# EasyPass
EasyPass is a Java Swing desktop application for exploring and recording transport ticket reservations. The project provides separate booking screens for air travel, buses, trains, and launches, with submitted data stored in a local MySQL database.
## Features
- Swing-based desktop interface
- Separate forms for air, bus, rail, and launch reservations
- Passenger name, contact, gender, route, and travel date fields
- MySQL-backed booking records
- Prepared SQL statements for booking submissions
- NetBeans IDE project configuration
## Technology Stack
- Java 20
- Java Swing
- Ant / NetBeans
- MySQL
- MySQL Connector/J
## Project Structure
```text
EasyPass/
  build/                  Generated classes and build artifacts
  nbproject/              NetBeans project configuration
  src/
    TicketManagementSystem.java
    EasyPass1/            Welcome screen and shared images
    Services/             Air, bus, rail, and launch booking forms
    Login-SignUp-java/    Additional login and sign-up example
  build.xml
  manifest.mf
```
## Prerequisites
- JDK 20
- Apache Ant
- NetBeans IDE (recommended)
- MySQL Server
- MySQL Connector/J 8.1.0
## Database Setup
The booking forms connect to a MySQL database using:
```text
jdbc:mysql://localhost:3306/ilog_in
```
Create a database named `ilog_in`, then create tables matching the fields used by the forms. The expected table and column structure is:
| Table | Columns |
| --- | --- |
| `bus` | `Name`, `Phone`, `Gender`, `From`, `To`, `Date` |
| `rail` | `Name`, `Phone`, `Gender`, `From`, `To`, `Date` |
| `launch` | `Name`, `Phone`, `Gender`, `From`, `To`, `Date` |
| `biman1` | `Name`, `Email`, `Gender`, `Landing`, `TakeOff`, `Date` |
Example schema:
```sql
CREATE DATABASE IF NOT EXISTS ilog_in;
USE ilog_in;
CREATE TABLE bus (
  Name VARCHAR(100),
  Phone VARCHAR(30),
  Gender VARCHAR(20),
  `From` VARCHAR(100),
  `To` VARCHAR(100),
  Date DATE
);
CREATE TABLE rail (
  Name VARCHAR(100),
  Phone VARCHAR(30),
  Gender VARCHAR(20),
  `From` VARCHAR(100),
  `To` VARCHAR(100),
  Date DATE
);
CREATE TABLE launch (
  Name VARCHAR(100),
  Phone VARCHAR(30),
  Gender VARCHAR(20),
  `From` VARCHAR(100),
  `To` VARCHAR(100),
  Date DATE
);
CREATE TABLE biman1 (
  Name VARCHAR(100),
  Email VARCHAR(150),
  Gender VARCHAR(20),
  Landing VARCHAR(100),
  TakeOff VARCHAR(100),
  Date VARCHAR(30)
);
```
The current database connection is configured with username `root` and password `root`. Update the `DriverManager.getConnection(...)` calls in the service classes to match your MySQL credentials, or replace the credentials with environment-based configuration before using the application outside development.
## Configure the MySQL Connector
The NetBeans project currently references:
```text
C:\Jar File\mysql-connector-j-8.1.0.jar
```
Update `EasyPass/nbproject/project.properties` to point to the connector JAR on your system, for example:
```properties
file.reference.mysql-connector-j-8.1.0.jar=/path/to/mysql-connector-j-8.1.0.jar
```
Then add the JAR to the project's Libraries in NetBeans if it is not already resolved.
## Build and Run
### NetBeans
1. Open NetBeans.
2. Choose **File > Open Project**.
3. Select the `EasyPass` directory.
4. Set up MySQL and the Connector/J JAR.
5. Run the project. The configured main class is `TicketManagementSystem`.
### Ant
From the repository root:
```bash
cd EasyPass
ant clean jar
java -jar dist/EasyPass.jar
```
If Ant cannot resolve the JAR reference, update `nbproject/project.properties` before building.
## Current Entry Points
The NetBeans configuration launches `TicketManagementSystem`, a basic ticket-booking Swing demo. The project also contains `EasyPass1.Welcome`, which presents buttons for the air, bus, rail, and launch booking screens.
## Notes
- This repository is a student/learning project and does not represent a production ticketing service.
- Booking currently stores form submissions; it does not contact real transport providers or process payments.
- Database credentials and some demo credentials are hardcoded in the source.
- The repository contains generated build output and multiple experimental/demo forms.
## Author
- Mezbah Uddin

