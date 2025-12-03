### Setup Kernal env varisble

 uv venv --python 3.13 .venvRagProjectEnv
 source .venvRagProjectEnv/bin/activate
 uv pip install -r requirements.txt

- Create .env file to host your openAI, Google Gemini or external services keys 
- You can switch the LLM  / and Embeddings to use Ollama or OpenAI models as you follow the notebook