# CS 360 – Mobile Architecture and Programming

## Weight Tracker Application – Project Reflection

### 1. Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

The application I developed was a weight tracker that allows users to record their daily weight, view previous entries, and set a personal weight goal. The application also provides account creation, authentication, persistent data storage, and SMS notifications when a user reaches their goal. The primary purpose was to provide users with a simple and convenient way to track their progress over time.

### 2. What screens and features were necessary to support user needs and produce a user-centered UI? How did your UI designs keep users in mind? Why were your designs successful?

My application included a login screen, registration screen, dashboard, weight history screen, and screens for managing weight entries, goals, and SMS notifications. When designing the application, I focused on simplicity, consistency, and ease of navigation. I wanted users to be able to access important information and perform common tasks without having to navigate through numerous screens. I believe the design was successful because it provided the required functionality while maintaining a clean and straightforward interface.

### 3. How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

My approach was to break the application into smaller, manageable components and develop each feature individually. I used Java for the application logic, XML for the user interface, and SQLite for persistent data storage. I also focused on keeping my code organized, reusable, and maintainable. These are strategies I already utilize in my professional experience as a software developer and will continue to apply to future mobile and web development projects.

### 4. How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

I tested the application throughout development using the Android Emulator and Android Studio's debugging tools. I tested account creation, authentication, database operations, goal tracking, and SMS notifications. I also used two Android emulators to verify that SMS messages could successfully be sent and received. Testing helped me identify issues with application logic and verify that the individual components worked together as intended.

### 5. Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

One of the more challenging aspects of development was implementing and testing SMS notifications. I needed to ensure that notifications were only sent when a user achieved their goal and had granted the necessary permissions. I used breakpoints to examine the notification logic and multiple Android emulators to test communication between devices. This allowed me to overcome the challenge without requiring multiple physical Android devices.

### 6. In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

I believe the database implementation was where I best demonstrated my existing knowledge and professional experience. Having worked extensively with databases in web development, I was able to apply that experience to SQLite by creating separate tables for users, weight entries, and goals. I also implemented CRUD operations and ensured that each user's information was associated with their individual account. This project allowed me to apply my existing development skills in a native mobile application environment.
