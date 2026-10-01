cd /d C:\AskIT\dxc-agentic-ai

git remote set-url upstream https://github.com/askanilkumar/dxc-agentic-ai.git

git remote -v

git pull upstream main --no-edit -X ours

dir Day01\Content\ai_deployment_landscape.html

----------------------------------TEAM LEVEL GIT PUSH---------------
cd /d C:\AskIT\dxc-agentic-ai

git add teams

git commit -m "ADR-001 Team X"

git push origin HEAD
