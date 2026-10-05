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

