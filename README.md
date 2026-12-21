# Weight-Tracker-App

Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

Weight Tracker is an Android app that lets users record their daily weight, view their history in a grid, and work toward a personal goal weight. The requirements included user login and account creation, a persistent SQLite database with full create, read, update, and delete functionality, and an optional SMS alert when the user reaches their goal. The app addresses the need for a simple, private way to monitor weight progress over time, whether the user's goal is to lose weight or gain it.

What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?

The app has five main screens: login, the weight grid, add weight, set goal, and text message alerts, with the grid showing the user's current weight and goal weight at the top for quick reference. I kept users in mind with clear labels, input hints, specific error messages for invalid entries, an empty state message guiding new users, and a confirmation dialog before deleting an entry. The designs were successful because each screen has one clear purpose, so users always know what to do next without needing instructions.

How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

I built the app one layer at a time, starting with the database, then the screens, and finally the SMS feature. I kept each class focused on a single job, with DatabaseHelper handling SQLite operations, each Activity handling one screen, and GoalNotifier handling goal checking and texting, along with consistent naming and in-line comments throughout. In the future, separating data, display, and logic into focused classes will make larger apps easier to test, debug, and expand.

How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

I ran tests in the Android Emulator to ensure that all aspects of the application worked, including account creation, correct and incorrect logins, adding, editing, and deleting entries, setting a goal, and confirming data persisted after closing and reopening the app. I also tested both SMS permission outcomes, verifying that granting permission sends the goal alert while denying it leaves the rest of the app fully functional. Testing is important because it catches problems early, and it revealed edge cases I needed to handle, such as invalid input and making sure the goal text is only sent the first time the goal is reached.

Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

The biggest challenge was the goal notification logic, since a goal can mean losing weight or gaining weight, so a simple below the goal check would not work for every user. I solved this by comparing the goal to the user's starting weight to determine the direction, then checking whether the newest entry had reached the goal in that direction. I also made sure the congratulatory text is sent only once and that the app keeps working normally for users who decline the SMS permission.

In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

I was particularly successful with the database and account security component. Instead of storing passwords as plain text, I used a random salt with SHA-256 hashing so users' actual passwords cannot be read from the database. The database also separates users, weight entries, and goals into their own tables linked by user ID, demonstrating my understanding of database design, data persistence, and basic security practices in mobile development.
