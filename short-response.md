# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1:

Why is it unsafe to make requests to a third-party API (like Giphy) directly from frontend JavaScript code? What specific risk does this create, and how can a malicious user exploit it?

**Your answer here**:

It is unsafe to make request to a third-party API directly from the frontend JavaScript code because then everyone that enters the website will be able to inspect the code through the browser and view the API key since anyone can inspect front end code due to the browser needing that code to display what the user sees.


## Question 2:

What is the proxy server strategy? How does it help avoid exposing API Keys in client-side code while still providing access to APIs that require keys?

**Your answer here**:

The proxy server strategy is making the backend server handle the fetching with the API key so that the backend server can then send to the frontend. This makes the server that is handling the fetch with the API key a proxy server, or the middle man. It helps avoid exposing API keys because now the API keys exist only in the backend side of the server making the client-side unable to see the API key, and so only the developer could see the API key, and it wouldn't be in the frontend when you inspect it in the browser. 

## Question 3:

What is an environment variable, and why do we store API keys in a .env file instead of directly in source code? What role does .gitignore play in this setup, and what could go wrong if the .env file were accidentally committed to GitHub?

**Your answer here**:

A environment variable is a variable that holds hidden information outside of the JavaScript codebase or github. We store API keys in a .env file instead of directly in the source code because then we can use the `dotenv` package to use the `dotenv.config()` method that will check all the `.env` files and put them in the process.env object which we can then use to retrieve information in the .env file. The .env file is going to be written in the `.gitignore` file and the `.gitignore` file ignores all the files written in it. So when ever we push to github it will send all the files except the files written in the `.gitignore` file to github, this makes sure the .env files isn't sent to github. If the .env file is accidentally committed to Github then anyone viewing the code on Github will be able to see the API key and use it for there own. 
