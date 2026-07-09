# RAG ChatBot Using LangChain and Streamlit

A Retrieval-Augmented Generation (RAG) chatbot built with **LangChain** and **Streamlit**, supporting **OpenAI (ChatGPT)**, **Groq**, and **Llama** as backends. Upload your PDF, DOCX, or TXT files and chat with them directly.

## Python Environment

### 1. Install Packages

```bash
pip install -r requirements.txt
```

### 2. Set API Key

- Create a new `openai api key` at: https://platform.openai.com/api-keys

  <img src="Images/create_api_key.png" alt="create_api_key" style="zoom: 100%;" />

- Copy it into your `.env` file:

  ```
  OPENAI_API_KEY="Your API KEY"
  ```

### 3. Run Simple Version on Colab (only supports one PDF file)

- Import `colab.ipynb` into Google Colab.
- Drag your PDF file into Google Colab and change the file name in the code:

  ```python
  loader = PyPDFLoader("data.pdf")
  ```

- Input your `openai api key` in `ChatOpenAI()`:

  ```python
  llm = ChatOpenAI(model_name="gpt-3.5-turbo", openai_api_key="")
  ```

- You can change the embedding model by searching on HuggingFace:

  ```python
  embedding = HuggingFaceEmbeddings(model_name="sentence-transformers/xxxxxxx")
  ```

- Ask questions and get answers on Google Colab:

  <img src="Images/simple_colab_version.png" style="zoom: 100%;" />

### 4. Run Streamlit on Colab

- Import `localtunnel.ipynb` into Google Colab.
- Input your `openai api key` in `ChatOpenAI()`:

  ```python
  llm = ChatOpenAI(
      model_name="gpt-3.5-turbo",
      temperature=0.1,
      openai_api_key=""
  )
  ```

- You can change the embedding model by searching on HuggingFace:

  ```python
  embedding = HuggingFaceEmbeddings(
      model_name="sentence-transformers/xxxxxxx",
      model_kwargs={"device": "cpu"}
  )
  ```

- You'll get three URLs, but you **don't need to** click any of them — stop this cell.

  <img src="Images/npx_url.png" alt="npx url" style="zoom: 100%;" />

- Run the next cell to get the tunnel password:

  <img src="Images/get_curl_password.png" alt="get curl password" style="zoom: 100%;" />

- Run the cell above again — you'll see three URLs. Click the **last URL** and you'll see the web page below:

  <img src="Images/password_UI.png" alt="password UI" style="zoom: 100%;" />

- Enter the tunnel password you got in the previous step. Then you can see the Streamlit WebUI:

  <img src="Images/streamlit_ui.png" alt="streamlit ui" style="zoom: 100%;" />

### 5. Run Streamlit on a Local Computer

```bash
streamlit run app.py
```

After running this command, you'll see the WebUI shown above. On the **left side**, choose "Browse files" to upload multiple files (PDF, DOC, or TXT format). If you hit **AxiosError: Request failed with status code 403** while uploading, try:

```bash
streamlit run app.py --server.enableXsrfProtection false
```

Then you should be able to upload files successfully:

<img src="Images/upload_files.png" style="zoom: 100%;" />

Wait for the embedding model to convert your files into high-dimensional vectors and store them in a database. A new folder will appear on your local computer:

<img src="Images/new_folder.png" style="zoom: 100%;" />

Then you'll see the chat interface:

<img src="Images/start_ui.png" style="zoom: 100%;" />

Enter your question and click **Send** to chat with the RAG system — you may need to wait about 15 seconds after sending a query:

<img src="Images/chat.png" style="zoom: 100%;" />

### 6. Compare RAG With Original ChatGPT

```bash
python compare.py
```

The code is almost the same as `colab.ipynb`, but also prints the response from the original ChatGPT. When you enter a question, you'll see responses from both the RAG system and the original ChatGPT side by side.

### 7. Deploy Your App

- Fork this GitHub repo into your own GitHub account:

  <img src="Images/fork.png" alt="fork" style="zoom: 100%;" />

- Set your `OPENAI_API_KEY` in the `.env` file (clone the repo locally, edit the file, and commit — or delete this file and upload a new `.env`):

  <img src="Images/set_key.png" alt="set key" style="zoom: 100%;" />

  > ⚠️ **Never commit a real API key.** Treat `.env` as a secret — keep it in `.gitignore` and rotate any key that has ever been exposed in a screenshot, commit, or public repo.

- Go to https://share.streamlit.io/ and log in with your GitHub account.
- Click **New app**:

  <img src="Images/create_new_app.png" alt="create new app" style="zoom: 100%;" />

- Enter your GitHub repo URL in **Repository** and change the **Main file path** to `app.py`:

  <img src="Images/add_repo_url.png" alt="add repo url" style="zoom: 100%;" />

- Click **Deploy!** and wait for all packages in `requirements.txt` to install — you'll see the progress:

  <img src="Images/deploy_process.png" alt="deploy process" style="zoom: 100%;" />

- Once it's done, you can use it:

  <img src="Images/successfully_deploy_and_use.png" alt="successfully deployed" style="zoom: 100%;" />

- Now you can share your app link with others. Back on https://share.streamlit.io/, you'll see your application listed:

  <img src="Images/see_your_app.png" alt="see your app" style="zoom: 100%;" />

### 8. Use Groq for Faster Inference

- Get your `GROQ_API_KEY` at https://console.groq.com/keys.
- Set it in your `.env` file.
- Follow all steps in **Part 7**, but change the **Main file path** to `app-groq.py`.

### 9. Use Llama Model

- Get your `LLAMA_API_KEY` at https://console.llama-api.com/account/api-token.
- Set it in your `.env` file.
- Follow all steps in **Part 7**, but change the **Main file path** to `app-llama.py`.

### 10. Warning

Since others will be using your `OPENAI_API_KEY`, `GROQ_API_KEY`, and `LLAMA_API_KEY` when you share your deployed app, all costs will be charged to your account. Be cautious when sharing it, and promptly delete the deployed app if needed.

## Repository Structure

```
.
├── app.py                  # Streamlit app (OpenAI/ChatGPT backend)
├── app-groq.py              # Streamlit app (Groq backend)
├── app-llama.py             # Streamlit app (Llama backend)
├── compare.py               # Compare RAG output vs. plain ChatGPT
├── read-sqlite.py           # Inspect Chroma's underlying SQLite store
├── colab.ipynb              # Simple single-PDF Colab version (OpenAI)
├── colab-gemini.ipynb       # Colab version using Gemini
├── colab-llama.ipynb        # Colab version using Llama
├── localtunnel.ipynb        # Run Streamlit on Colab via localtunnel
├── requirements.txt
├── Images/                  # Screenshots used in this README
└── .env                     # API keys (NOT committed — see .gitignore)
```

## License

Feel free to fork and adapt this project for your own use.
