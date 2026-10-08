---------------------------DAY 5 - 07 OCT 2026---------------------

run SYNC.BAT IN C:\askit\dxc-agentic-ai folder

cd /d C:\AskIT\dxc-agentic-ai

python -m pip install -r Day03\Labs\lab02-askit-rag-app-azure\requirements.txt

cd Day03\Labs\lab02-askit-rag-app-azure

python -m streamlit run app.py

-----
version: 1.0.0
schema: v1
models:
  - name: GPT-5.4 mini
    provider: azure
    model: gpt-5.4-mini-1
    apiBase: https://director-9575-resource.openai.azure.com/
    apiKey: GKNJCToLx8M4ZmSIjmOAFAc66Q07dv2M5k1NRkIHVhMHQUfFB4ewJQQJ99CIACMsfrFXJ3w3AAAAACOG4SBj
    env:
      apiVersion: 2025-04-01-preview
      deployment: gpt-5.4-mini-1
    roles: [chat, edit, apply]
    capabilities: [tool_use]
    defaultCompletionOptions:
      maxTokens: 8000


RAG question -My VPN still shows error 809 after the basic checks. What should I do next?









