---------------DAY 7 9 OCT 2026--------------------------


git fetch upstream
git diff --stat upstream/main -- Day07/Labs/lab06-askit-langchain-agent askit_core askit_data

echo $env:ASKIT_INCIDENT; echo $env:ASKIT_TOOLS_DOWN
python -c "from askit_core.tools import get_ticket; print(get_ticket('TKT-0004'))"



PS C:\askit\dxc-agentic-ai\Day07\Labs\lab06-askit-langchain-agent> python check.py 6a
.F..                                                                                                                                     [100%]
 FAILURES ===================================================================
____________________________________________________________ test_6a_2_make_tools _____________________________________________________________
tests\test_lab06.py:90: in test_6a_2_make_tools
    assert tools[1].invoke({"ticket_id": "TKT-0004"})["subject"] == "VPN not connecting"
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
E   KeyError: 'subject'
=========================================================== short test summary info ===========================================================
FAILED tests/test_lab06.py::test_6a_2_make_tools - KeyError: 'subject'
1 failed, 3 passed, 12 deselected in 1.41s

Write a Python function triage(ticket) in triage.py that prioritizes IT support tickets.
ticket is a dict with title, description, affected_users.
Return a dict with priority, queue and sla_hours.
Save it as vibe/triage.py


Spec change: in sdd/SPEC.md, R5 now says an empty, blank or spaces-only title raises ValueError. Update sdd/SPEC.md, then update sdd/triage.py to match. Change only what is needed.


1) DAILY SYNC

SYNC.bat 

3 Options to run this:-
1) Directly run type - sync.bat -  in C:/askIT/dxc-agentic-ai)
2) In VS Code Terminal - type .\sync.bat
3) In Window****plorer - Just double click on sync.bat file


2) ADDING gpt-5.4-mini in VSCode GitHub Copilot from my Azure Foundary

Open VS Code - Github Copilot (Press Control + Shift +I)
In the chat window - Manage Models
Add Models - Azure
Give a name -AzureFoundary
Enter API Key - GKNJCToLx8M4ZmSIjmOAFAc66Q07dv2M5k1NRkIHVhMHQUfFB4ewJQQJ99CIACMsfrFXJ3w3AAAAACOG4SBj
Then config file will open. Enter the following:-
---------------------------------------------------------------
[
	{
		"name": "Azure",
		"vendor": "azure",
		"apiKey": "${input:chat.lm.secret.466e5370}",
		"models": [
			{
				"id": "gpt-5.4-mini-1",
				"name": "GPT-5.4 mini (Azure)",
				"url": "https://director-9575-resource.services.ai.azure.com/openai/v1/chat/completions",
				"toolCalling": true,
				"vision": true,
				"maxInputTokens": 128000,
				"maxOutputTokens": 32000
			}
		]
	}
]
-----------------------------------------------------------------------------------------
Save . Go back to Chat Window and test the prompt by selecting Agent + GPT-5.4-Mini 


--------------------------------Vibe Coding Help---------------------------------

Replace each blank like this:

R7: (type : treat it as an empty string, do not raise an error)
R8: (type : no logging, the function stays pure with no I/O)

Why these two:

R7: a missing description shouldn’t break a ticket, and it’s consistent with R6, where a missing user count defaults to 1.
R8: the spec’s Purpose already says “pure function, no I/O”, so logging would contradict it.

The tests accept either choice.

--------------------------------------------------------------------------------------------------------------

---------------------------DAY 5 - 07 OCT 2026---------------------
run SYNC.BAT IN C:\askit\dxc-agentic-ai folder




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



------------------DAY 4 - 6 OCT 2026---------------------------------------------------------

HOW TO QUICKLY START DAY 4 :-

cd /d C:\askIT\dxc-agentic-ai
git remote -v
git add -A
git commit -m "save"
git pull upstream main --no-reba***** ours --no-edit
git push origin main



ANY ERROR - DO THE BELOW:-
git remote -v (to check that upstream is https://github.com/askanilkumar/dxc-agentic-ai.git and origin is their own fork)
If upstream is missing, run 
git remote add upstream https://github.com/askanilkumar/dxc-agentic-ai.git.

If git commit says "Please tell me who you are": run 
git config --global user.name "yourname" 
and 
git config --global user.email "you@mail.com", then repeat the commit.


----------------------KEYS FOR PRIYA----------------

AKIA4UTAL3HC72DZZWM2	

Ae/8eYl2Wv/N6tq+nN1LadFmzDGNphnvWUyeQS1/




------------------DAY 3 - 5 OCT 2026---------------------------------------------------------

HOW TO START THE DAY 3:-

Run below command one by one on the VM:-

cd /d C:\AskIT\dxc-agentic-ai
git add -A
git commit -m "save my work"
git fetch upstream
git merge upstream/main -X ours --no-edit



---------------If conflict--------------------

git rm -f progress/S01_live.json
git commit -m "merge upstream" --no-edit


------------------------STASH------------OUR SAVIOUR COMMAND------------
git merge --abort
git stash push -u -m "day1 work"
git reset --hard upstream/main
START_DAY 3


-------------------------
python -m pip install -r requirements.txt

-------------Lab02_embeddings.py----------------------

def embed(client, text, dimensions=512):
    """Return the embedding of `text` as a list of floats."""
    # TODO-1: Call Titan Text Embeddings v2 through Bedrock.
    #   body = json.dumps({"inputText": text, "dimensions": dimensions, "normalize": True})
    #   response = client.invoke_model(modelId=EMBED_MODEL, body=body)
    #   result = json.loads(response["body"].read())
    #   return result["embedding"]
    body = json.dumps({"inputText": text, "dimensions": dimensions, "normalize": True})
    response = client.invoke_model(modelId=EMBED_MODEL, body=body)
    return json.loads(response["body"].read())["embedding"]


def cosine(a, b):
    """Cosine similarity between two vectors: 1 = same meaning, ~0 = unrelated."""
    # TODO-2: dot(a, b) / (norm(a) * norm(b))   -> use np.dot and np.linalg.norm
    #   Return a plain Python float.
    a, b = np.asarray(a, dtype=float), np.asarray(b, dtype=float)
    return float(np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b)))



def top_k(query_vec, items, k=3):
    """items = [{"id": ..., "vector": [...]}, ...]
    Return the k most similar items as [{"id": ..., "score": ...}], highest score first."""
    # TODO-3: score every item with cosine(query_vec, item["vector"]),
    #   sort by score (highest first) and return the first k as {"id", "score"} dicts.
    scored = [{"id": it["id"], "score": cosine(query_vec, it["vector"])} for it in items]
    return sorted(scored, key=lambda h: h["score"], reverse=True)[:k]

------------------BEFORE RAG LAB RUN THIS IN lab-2-askit-rag-app folder-------------------------

python -m pip install -r requirements.txt

python -m streamlit run app.py



{
  "error": {
    "message": "Insufficient quota available for instant inference."
  }
}
------------





def run_agent(question, call_model=None, max_steps=MAX_STEPS, approve=None):
    call_model = call_model or provider.ask_model
    messages = [{"role": "user", "content": [{"text": question}]}]
    result = {"answer": "", "steps": 0, "handoff": False, "trace": [], "messages": messages,
              "input_tokens": 0, "output_tokens": 0}
    history = []

    for step in range(1, max_steps + 1):
        response = call_model(messages)
        result["steps"] = step
        add_usage(result, response)
        requests = get_tool_requests(response)

        if not requests:
            result["answer"] = final_text(response)
            say(result, f"Step {step}: ✅ final answer")
            return result

        messages.append(response["output"]["message"])
        blocks = []
        for req in requests:
            if STOP_ON_REPEAT and is_repeat(history, req["name"], req["input"]):
                return give_up(result, "I kept repeating the same action, so a human will take over.")
            history.append((req["name"], req["input"]))
            output = run_tool_safely(req["name"], req["input"], approve)
            say(result, f"Step {step}: 🔧 {req['name']}({short(req['input'])}) -> {short(output)}")
            blocks.append(make_tool_result(req["id"], output))
        messages.append({"role": "user", "content": blocks})

    return give_up(result, f"I could not finish within {max_steps} steps, so a human will take over.")