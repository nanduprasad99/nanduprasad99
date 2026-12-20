# Hi, I’m Nandu Prasad 👋

I’m a **Lead Cloud Engineer at DOTIN Solutions LLP**. I build Java and Spring Boot APIs and deploy applications to the cloud. I’m especially interested in how backend systems keep records consistent when several people work on the same order.

## Featured project · [Gas Cylinder Management System](https://github.com/nanduprasad99/gas-cylinder-management-system)

I built GCMS to help a gas distributor track individual cylinders from dispatch through delivery, return and refill. Drivers and customers use Android apps, and administrators manage inventory and approvals through a React dashboard.

**What happens when two drivers request the same cylinder?** The first request reserves the cylinder while it remains physically in stock. A unique database constraint prevents a second pending request from claiming it. Admin approval changes the inventory status, while rejection releases the reservation.

[Load approval logic](https://github.com/nanduprasad99/gas-cylinder-management-system/blob/main/backend/src/main/java/com/nandu/gcms/controller/DriverLoads.java) · [MySQL schema](https://github.com/nanduprasad99/gas-cylinder-management-system/blob/main/backend/src/main/resources/schema.sql) · [API test scenarios](https://github.com/nanduprasad99/gas-cylinder-management-system/blob/main/tests/cases.cjs)

## Tools I use

- **Backend** · Java 21, Spring Boot, Spring Data JPA, MySQL
- **Cloud and delivery** · Docker, Railway, Firebase Hosting, Firebase Cloud Messaging
- **Web and mobile** · React, Vite, Android (Java)

## More repositories

[Spring Boot and JPA](https://github.com/nanduprasad99/springboot-backend-project) · [Core Java](https://github.com/nanduprasad99/core-java-practice) · [Data structures and algorithms](https://github.com/nanduprasad99/dsa-java)

[Connect with me on LinkedIn](https://linkedin.com/in/nandu-prasad-98a32b155)
