# AI Code Debugger

A Streamlit app that uses Google's Gemini API to inspect a screenshot of code or
an error message and return either progressive hints or a suggested fix.

## Features

- Upload PNG, JPG, or JPEG screenshots.
- Choose **Hints** or **Solution with code**.
- Send the screenshot for analysis only after clicking **Debug Code**.
- Get a Markdown-formatted explanation from Gemini.
- Load the local API key from `.env`; use Streamlit secrets when deployed.

## Run locally

1. Use Python 3.10 or newer.
2. Install the dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Create a `.env` file in the project root:

   ```dotenv
   GEMINI_API_KEY=your-gemini-api-key
   ```

4. Start the app:

   ```bash
   streamlit run app.py
   ```

Keep `.env` private. It is excluded from Git by `.gitignore`.

## Deploy to Streamlit Community Cloud

1. Push this repository to GitHub.
2. In [Streamlit Community Cloud](https://share.streamlit.io/), create an app
   from `mohammademon10/ai-code-debugger`, select the `main` branch and set the
   app file path to `app.py`.
3. In the app's **Settings → Secrets**, add:

   ```toml
   GEMINI_API_KEY = "your-gemini-api-key"
   ```

4. Deploy the app. Do not commit the API key or a `secrets.toml` file.

## Notes

Gemini's analysis is a suggestion, not a guarantee. Review generated code before
using it, and avoid uploading screenshots that contain credentials or other
sensitive information.