cd /d C:\AskIT\dxc-agentic-ai

git remote set-url upstream https://github.com/askanilkumar/dxc-agentic-ai.git

git remote -v

git pull upstream main --no-edit -X ours

dir Day01\Content\ai_deployment_landscape.html

----------------------------------TEAM LEVEL GIT PUSH---------------

cd /d C:\AskIT\dxc-agentic-ai

git add teams

git commit -m "ADR-001 FILE CREATOR NAME"

git push origin HEAD

------------------ NFRs for ADR 1 ----------------------------------


The main NFRs (Non-Functional Requirements) in this case are:
- Performance / latency: RAG answers < 8 sec, letters < 1 min, summaries < 2 min.
- Scalability: handle 3× peak traffic and seasonal spikes.   
- Security & privacy: protect personal + health data.    
- Data residency: customer data should stay in India wherever possible.    
- Cost: AI operating cost around $4,000/month.    
- Quality / accuracy: summaries must have <2% factual errors.    
- Operability / maintainability: small team—3 developers + 1 SRE, no dedicated GPU/MLOps engineer.    
- Governance: human adjuster must approve before anything reaches the customer.

=======================
HOW TO START THE DAY 3:-

Run below command one by one :-

cd /d C:\AskIT\dxc-agentic-ai
git add -A
git commit -m "save my work"
git fetch upstream
git merge upstream/main -X ours --no-edit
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





