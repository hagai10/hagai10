# Hi, I'm Hagai

I have a B.Sc. in Computer Science (GPA 90) and I'm looking for a first job in AI automation and implementation.

Since November 2026 I have been designing systems for small businesses and leading their development with Claude Code. I gather the requirements with the client, test every release and hand the system over.

## Current work

### Repair-ticket system for Udi Handasa
Udi Handasa is a heavy-equipment repair company, and its staff use the system every day on their phones and PCs. It runs on Firebase with Google sign-in, and every business rule is checked on the server. Cloud Functions send push notifications, back up each month to Excel and clean up unused photos. I maintain it under a service agreement. 121 automated tests check the server rules and the rest of the system, and they run before every release. The code is private, so here is how it works:

![Repair tickets system architecture](Repair-Tickets-Architecture.png)

### Family hub app
In daily use by my household, and made for many households. It has shopping lists, recipes, menus, family events, and a monthly budget. Each household has its own members and data, and new people join with an invite code. The database keeps the households separate, so one household can't see another's data. Changes show up live on the other phones, and the lists also work offline. As the owner, I have an admin page that shows only numbers per household, never their content, and lets me block a household that abuses the app. I designed it and led development with Claude Code.

![Family hub app architecture](Family-Hub-Architecture.png)

### Customer messaging tool
Sends personalized updates to a business's customers by email or WhatsApp, from a Google Sheet or an Excel file. It runs on Google Apps Script. Finished and tested, not yet handed over to a client.

![Customer messaging tool architecture](Messaging-Bot-Architecture.png)

## How I maintain my projects

Every month a scheduled Claude Code task checks each project. It looks at dependency alerts, runs the automated tests and reviews the code changes for security issues with a Claude Code skill I designed for my own apps.

## Earlier work

- [league-management-server](https://github.com/hagai10/league-management-server): the backend of my final-year project, a football betting web app. Java, Spring Boot, Hibernate, MySQL.
- [java-practice](https://github.com/hagai10/java-practice): LeetCode problems and other Java exercises.

## Contact

[LinkedIn](https://www.linkedin.com/in/hagai-haimi)
