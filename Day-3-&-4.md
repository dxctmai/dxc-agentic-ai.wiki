RAG question -My VPN still shows error 809 after the basic checks. What should I do next?

------------------DAY 4 - 6 OCT 2026---------------------------------------------------------

HOW TO QUICKLY START DAY 4 :-

cd /d C:\askIT\dxc-agentic-ai
git remote -v
git add -A
git commit -m "save"
git pull upstream main --no-rebase -X ours --no-edit
git push origin main

ANY ERROR - DO THE BELOW:-
git remote -v (to check that upstream is https://github.com/askanilkumar/dxc-agentic-ai.git and origin is their own fork)
If upstream is missing, run 
git remote add upstream https://github.com/askanilkumar/dxc-agentic-ai.git.

If git commit says "Please tell me who you are": run 
git config --global user.name "yourname" 
and 
git config --global user.email "you@mail.com", then repeat the commit.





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



