Names:  
 Phiri Thomas  2420995  Writing / Reflection 
 Kanyembo Prince  2420926 - Pattern research 
 Mwamba Emmanuel  2420928 - Diagrams 
Task: Group Discussion 
Course: Software Design 
Program: BSE 
Semester: 1, Year 2 
 
 
 
# Reflection

For our system, we selected design patterns that matched the main needs of a real-time community 
event app. The Singleton pattern ensures there is only one central Event Manager to handle all 
event registrations, making it easier to manage multiple users registering at once. The Observer 
pattern helps users receive instant notifications whenever an event update occurs, while the Factory 
pattern allows the system to easily create different notification types such as confirmations or event 
alerts. 
To make the app more engaging, we applied the Strategy pattern for the AI Suggester, allowing it to 
recommend similar events based on each users preferences. We also included Command and 
Logging concepts to record all user activities for admin review and system tracking. 
The main challenge was keeping the design simple but effective. While these patterns improve 
structure and maintainability, handling a very high number of users may require more advanced 
optimization later. To prevent double-booking, we addressed concurrency by using basic control 
methods like locks or queues. We also considered ethical aspects, especially user privacy in 
notifications and event logging. 
AI assistance was useful in identifying suitable patterns, such as using the Observer for real-time 
updates and Factory for flexible notification creation, which we customized to fit our design. 
 
# Conclusion

Our design shows both the static structure (through the Class Diagram) and the dynamic behaviour 
(through the Sequence Diagram) of the community event app. The patterns we used make the 
system easy to maintain, support multiple users at once, and enable real-time communication 
between the app and its users. 
Overall, the model meets the activity goals  it demonstrates good use of design patterns, handles 
concurrency, protects user data, and lays a solid foundation for real implementation. 
 
 

 
## Pattern research

1. Singleton Pattern

This pattern ensures only one instance of a class exists in the system. In our design, the EventManager uses the Singleton pattern to manage all events and notifications. It keeps data consistent and avoids problems like double bookings.

Why we used it: To make sure all users access the same event data.

Example: Only one EventManager controls all registrations.

2. Observer Pattern

This pattern lets one object (the Subject) notify many others (Observers) automatically when something changes. Here, the Event class acts as the Subject, and Users are Observers. When an event is full or updated, all subscribed users get notified right away.

Why we used it: To send real-time notifications to users.

Example: When a Yoga class is full, all users get an instant message.

3. Factory Pattern

The Factory pattern is used to create different types of objects easily. In our system, a NotificationFactory can make different messages like confirmation, alert, or suggestion notifications.

Why we used it: To simplify notification creation and make the system flexible.

Example: The system creates a confirmation message after registration automatically.

# Summary Table

- Singleton → One EventManager instance for all users.
- Observer → Events notify users instantly.
- Factory → Creates different types of notifications.

# Conclusion

These design patterns make our system reliable, fast, and easy to expand. Singleton keeps it consistent, Observer makes it real-time, and Factory makes it flexible for future updates.
 
 
 

 
# Class Diagram 
 
Our class diagram models the main components of a real-time event app. 
The EventManager acts as a central controller (Singleton) connecting users, events, notifications, and 
the AI suggester. 
 
The User and Notification classes represent how users interact with the system, while Event ensures 
proper registration and prevents overbooking. 
The design uses design patterns like Observer and Factory to make updates and notifications 
dynamic and flexible 
 

# Sequence Diagram 
 
This sequence diagram shows the flow when a user registers for an event. 
The EventManager acts as the main controller  it checks event availability, sends notifications, and 
triggers the AI suggester. 
 
Real-time behavior is achieved through notifications that immediately alert users, and concurrency is 
handled by verifying event capacity before confirming registration. 
 
 
