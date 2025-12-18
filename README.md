# AI Resume Critiquer

An intelligent tool that analyzes your resume against industry standards using the Groq API. Get instant, constructive feedback to improve your content, skills presentation, and experience descriptions.

## 🚀 Features

-   **Smart Analysis**: Uses advanced LLMs via Groq to review your resume.
-   **PDF & TXT Support**: Upload your resume in common formats.
-   **Job Role Targeting**: Optional input to tailor feedback for specific positions.
-   **Actionable Feedback**: Receives structured recommendations for improvement.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

-   **Python 3.11** or higher
-   **UV** (Optional)

## 🛠️ Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository_url>
    cd "resume critiquer"
    ```

2.  **Set up the environment:**
    Install dependencies using your preferred package manager.

    Using `uv`:
    ```bash
    uv sync
    ```

    Using `pip`:
    ```bash
    pip install -r requirements.txt
    ```
    *(Dependencies include: `streamlit`, `PyPDF2`, `groq`, `python-dotenv`)*

## 🔑 Configuration (.env Setup)

To use the AI Resume Critiquer, you must configure your Groq API key.

1.  **Get your Groq API Key:**
    -   Visit the [Groq Console](https://console.groq.com/keys).
    -   Create a new API key and copy it.

2.  **Create the `.env` file:**
    -   In the root directory of the "resume critiquer" folder, create a new file named `.env`.

3.  **Add your API Key:**
    -   Open the `.env` file and paste your key in the following format:

    ```env
    GROQ_API_KEY=<your_groq_api_key_here>
    ```

    *Replace `<your_groq_api_key_here>` with the actual key you copied.*

    > [!IMPORTANT]
    > Never share your `.env` file or commit it to version control. It is already verified to be in your `.gitignore`.

## 🏃‍♂️ Usage

Run the Streamlit application:

```bash
streamlit run main.py
```
*Or with uv:*
```bash
uv run streamlit run main.py
```

The application will launch in your default web browser on `http://localhost:8501`.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
