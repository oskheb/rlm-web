# RLM (React Local Model)

## Overview
This is a web app written in React. The main purpose of this project was to learn React, along with learning how to interact with local AI models, even those on remote servers. 

The application currently only supports the Ollama API, but can be expanded to support more APIs in the future. 

The user interface is similar to that of other chatbots. It is also fairly barebones and bugs can occur, especially in the UI. 

## How to run
1. Install [Ollama](https://ollama.com/).
2. Pull and install your preferred local model.
3. Run the Ollama API with your preferred model. 
4. Start this React app (`npm install` and `npm run dev` / `npm start`).
5. Enter the correct information into the fields on the main page. If you are running the API locally, the default address is `http://localhost:11434`.

### Example of field input
* **Server Address:** `http://localhost:11434`
* **Name of LLM Model:** `qwen2.5vl:7b`

## Screenshots

### Landing Page
Enter your Ollama server address and model name to connect:

<img src="src/assets/landing_page_example.png" alt="Landing page example" width="600">

### Chat Interface
Once connected, you can chat directly with your local model:

<img src="src/assets/chat_page_example.png" alt="Chat page example" width="767">
