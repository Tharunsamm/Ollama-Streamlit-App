requirements:

streamlit
ollama


# Custom LLM App using Streamlit and Ollama

A simple AI web app built with **Streamlit** and **Ollama** that allows users to enter a prompt and generate a response from a local language model.

## Project Overview

This project uses a Streamlit interface to interact with an Ollama model running locally on the machine. It provides a simple and user-friendly way to test prompts and receive AI-generated responses without using any paid API service.

## Features

- Built with Python
- Simple Streamlit web interface
- Connects to Ollama running locally
- Uses the `gemma3:270m` model
- Generates AI responses from user prompts
- No cloud API required

## Technologies Used

- Python
- Streamlit
- Ollama

## Project Structure

```bash
project-folder/
│
├── app.py
├── requirements.txt
└── README.md
```

## How It Works

1. The user enters a prompt in the text area.
2. When the user clicks **Generate Response**, the app sends the prompt to the Ollama model.
3. The model processes the prompt locally.
4. The response is displayed in the Streamlit app.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/yourusername/your-repository-name.git
cd your-repository-name
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

If you do not have a `requirements.txt` file yet, install manually:

```bash
pip install streamlit ollama
```

### 3. Install Ollama

Download and install Ollama from its official website.

### 4. Pull and run the model

```bash
ollama run gemma3:270m
```

Make sure Ollama is running on:

```bash
http://localhost:11434
```

### 5. Run the Streamlit app

```bash
streamlit run app.py
```

## Sample Use Case

This app can be used for:

- Testing local LLM responses
- Learning how Streamlit works
- Building beginner AI projects
- Understanding local model integration with Python

## Future Improvements

- Add chat history
- Add model selection dropdown
- Improve input validation
- Add better UI styling
- Support multiple local models

## Author

**Tharun Sammeta**  
Computer Science Graduate  
Aspiring Data Analyst and AI Enthusiast

## License

This project is for learning and portfolio purposes.



