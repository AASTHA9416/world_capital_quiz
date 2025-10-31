World Capital Quiz

This is a simple, fun web-based quiz game built with Node.js, Express, and EJS. It tests your knowledge of world capitals by presenting you with a country and asking you to type in the correct capital city.

The application keeps track of your score during your session and provides instant feedback on your answers.

💻 Tech Stack

Backend: Node.js, Express.js

Frontend: EJS (Embedded JavaScript templates)

Middleware: body-parser (for handling form data)

✨ Features

Random Questions: Randomly selects a country from an internal list for each question.

Instant Feedback: Tells you if your answer was correct or incorrect after each submission.

Score Tracking: Keeps a running total of your correct answers for the current session.

Restart: The score automatically resets when you visit the home page.

🚀 How to Run This Project

Clone the Repository:

git clone [https://github.com/AASTHA9416/world_capital_quiz.git](https://github.com/AASTHA9416/world_capital_quiz.git)
cd world_capital_quiz


Install Dependencies:

npm install express body-parser ejs


Run the Server:

node index.js


Open the App:
Your server is now running. Open your browser and go to:
http://localhost:3000

🔮 Future Improvements

This is a great starting point. Here are a few ways this project could be expanded:

Expand the Question List: The quiz array in index.js can be expanded with hundreds more countries and capitals.

Correct Data: The current data for the United States is incorrect (it lists New York as the capital). This can be corrected to Washington, D.C.

External Data: Move the quiz data into a separate JSON file or even a database to make it easier to manage.

Avoid Repeats: Implement logic to ensure the user doesn't get the same question twice in one session.

there is also files for docker 
to build image : docker compose build
to build and run container: docker compose up
to delete and stop container: docker compose down