# AI Code Debugger

A Streamlit app that uses Google's Gemini API to debug pasted code, error
messages, logs, source files, and screenshots. Its dark, centered interface
keeps the text composer, file attachments, and debugging action together.

## Features

- Paste code, error messages, or logs directly into the composer.
- Attach up to 10 PNG, JPG, JPEG, source-code, or text/log files at once.
- Analyze multiple files and screenshots together to trace related issues.
- Choose **Hints** or **Solution with code**.
- Send input for analysis only after clicking **Debug**.
- Get a Markdown-formatted explanation from Gemini.
- Load the local API key from `.env`; use Streamlit secrets when deployed.

Text files must be UTF-8 and at most 128 KB each. Keep the combined pasted and
uploaded text under 80,000 characters; images may be up to 8 MB each.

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
using it, and avoid pasting or uploading credentials or other sensitive
information.