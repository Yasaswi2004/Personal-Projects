# Interactive Fact Chatbot 🚀

![Chatbot Demo](https://placehold.co/800x400/000000/00ffff?text=Replace+this+with+a+GIF+of+your+chatbot!)
<!-- 
**IMPORTANT:** Replace the link above with a GIF or screenshot of your chatbot. 
A GIF is highly recommended! You can use a tool like Giphy Capture or ScreenToGif.
-->

An intelligent, multi-language chatbot built with pure HTML, CSS, and JavaScript, powered by the Google Gemini API. This project explores the capabilities of a "serverless" frontend architecture to create a rich, interactive, and visually stunning user experience.

---

## 🌟 About This Project

I created this chatbot to challenge myself and explore a fundamental question: **"How powerful can a purely client-side application be?"** The goal was to build a sophisticated, AI-driven application without writing a single line of backend code. I wanted to master direct API integration from the frontend and focus on creating a polished, engaging user experience.

This project demonstrates that with modern APIs like Google Gemini, a lean frontend stack is more than capable of delivering intelligent and complex applications.

---

## ✨ Key Features

This isn't just a simple Q&A bot. It's packed with features designed for engagement and a great user experience:

* **🧠 Intelligent Intent Recognition:** The chatbot uses a preliminary AI call to understand the user's intent. It knows the difference between a simple greeting ("Hello"), a request for a random fact ("Tell me something interesting"), and a specific query ("What are black holes?").

* **🌍 Multi-Language Support:** Users can instantly switch the conversation between 8 different languages (including English, Spanish, Hindi, and Telugu) via a simple dropdown. All prompts and responses are translated on the fly.

* **📚 Interactive Learning:**
    * **"Expand the fact" button:** Allows users to get a more detailed explanation of a fact they find interesting.
    * **"Next Fact" button:** Encourages continuous exploration by providing another fact on the same topic without needing to re-type the query.

* **🔭 Futuristic "Space Theme" UI:**
    * A custom, responsive UI that works flawlessly on desktop and mobile.
    * Features a "glassmorphism" design, an animated starfield background, and a sci-fi font to create an immersive experience.
    * **Offline First:** The UI is fully functional offline as all styles and scripts are embedded in a single HTML file.

---

## 🏛️ Architecture: Why Frontend-Only?

I made the deliberate architectural decision to build this application using only frontend technologies for several key reasons:

1.  **To Master API Integration:** The primary goal was to focus on client-side communication with a powerful, third-party AI service. This approach hones skills in handling asynchronous requests, managing API keys securely on the client-side for a portfolio project, and engineering effective prompts.

2.  **Zero-Dependency & Extreme Portability:** The entire application is a single `index.html` file. It can be hosted on any static site provider (like GitHub Pages), emailed, or even run locally from the filesystem without any setup, servers, or dependencies.

3.  **Modern "Serverless" Approach:** This project embraces a modern development pattern where the "backend" is effectively a collection of third-party APIs. It proves that complex logic and data processing can be offloaded to specialized services, allowing the frontend to focus purely on the user experience.

4.  **Performance:** With no server latency for the application logic, the UI is incredibly fast and responsive. All logic runs directly in the user's browser, with API calls being the only network dependency.

---

## 🛠️ Tech Stack

* **Frontend:** `HTML5`, `CSS3`, `JavaScript (ES6)`
* **AI & API:** `Google Gemini API` (utilizing the `gemini-2.5-flash-preview-05-20` model)

---

## 🚀 Getting Started

To run this project locally, follow these simple steps:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/personal-projects.git](https://github.com/your-username/personal-projects.git)
    ```

2.  **Get your API Key:**
    * Go to [Google AI Studio](https://aistudio.google.com/) and create a new API key.

3.  **Add the API Key to the code:**
    * Open the `index.html` file in your code editor.
    * Find the following JavaScript variable:
        ```javascript
        const apiKey = ""; // IMPORTANT: Replace with your API key
        ```
    * Paste your API key between the quotes.

    > **Security Warning**
    > Do not commit your API key directly to a public GitHub repository. This is suitable for a local portfolio project, but for a production application, keys should be handled via a secure backend or environment variables.

4.  **Run the application:**
    * Simply open the `index.html` file in your favorite web browser. That's it!