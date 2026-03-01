# Client-Server-Development

To keep this project maintainable and adaptable, I separated responsibilities between the dashboard and the database logic. I implemented database operations in a dedicated CRUD Python module (the AnimalShelter class) and kept the dashboard code focused on user interaction and display. This approach improves readability because the dashboard does not contain repeated connection logic or query code scattered across callbacks; it simply calls clearly named CRUD methods. 

A major advantage of working this way is that changes to the database layer (credentials, collection name, query patterns, error handling) can be made in one place without rewriting the dashboard. It also makes testing and troubleshooting easier because I can verify database operations independently from the UI. In the future, I could reuse this CRUD module in other projects that need MongoDB access- such as command-line tool, a REST API service, or a different dashboard-by keeping the interface the same and swapping only the UI layer. 

I approached this project by breaking the requirements into smaller, testable parts:
1. confirm the dataset is imported and indexed correctly
2. build and validate the CRUD layer
3. connect the dashboard components to the CRUD methods and verify the expected outputs.
When working through the dashboard requirements, I focused on turning the client's needs (Grazioso Salvare's filtering and review workflow) into concrete queries and UI behaviors, then tested each piece incrementally to reduce debugging complexity.

This project differed from many earlier assignments because it required designing around real-world constraints like data format, database performance, and secure authentication-rather than only implementing isolated algorithms. Techniques I would use in the future for similar client requests include clarifying requirements early (what fields matter, how filters should behave), validating data quality and indexes before building UI features, and designing reusable modules so the solution can evolve if the client changes requirements.

Computer scientists build systems that turn data into useful tools-by designing software, managing data safely, and creating solutions that are reliable, efficient, and understandable. This matters because organizations depend on accurate information and well-designed tools to make decisions quickly and reduce manual work.

In this project, the dashboard and database design help a company like Grazioso Salvare work more efficiently by making large datasets searchable and actionable. Instead of manually scanning raw records, staff can filter and review animals that match the organization's rescue criteria. The underlying CRUD module and database structure also make the system easier to maintain, which supports long-term use as the organization's data grows or their needs change.
