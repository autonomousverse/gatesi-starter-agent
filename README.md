# Gatesi starter agent (LangChain)

> **Protected by [Gatesi](https://gatesi.io), a firewall and flight recorder for AI agents.**
> Gatesi checks every action an agent takes before it runs: it blocks the dangerous ones, asks you on your phone
> about the in-between ones, and keeps a record you can replay. This starter shows it working. It runs with no
> account; connect your own Gatesi at https://gatesi.io when you want phone approvals and saved records.

A small working agent you can copy and change. It reads web pages, keeps notes and drafts emails. Gatesi sits in front
of every tool: dangerous actions are blocked, and the in-between ones ask you first.

It needs an AI key from any OpenAI-style service (a free Gemini key works). **No Gatesi account is needed.** By default the same rules Gatesi uses run inside the
notebook. When you want approvals on your phone and a saved record of every action, connect your own Gatesi.

## Run it in Colab (one cell, no terminal)

1. Get an AI key. A free Gemini key is the easiest: https://aistudio.google.com/apikey (OpenAI, Groq, OpenRouter, Anthropic, Mistral and local models work too)
2. Open https://colab.research.google.com and start a new notebook.
3. Paste this into the first cell and run it:

```python
import urllib.request
BASE = "https://gatesi.io"
for n in ["sdk/agentgate.py", "examples/starter/starter_agent.py"]:
    req = urllib.request.Request(BASE + "/" + n, headers={"User-Agent": "Mozilla/5.0"})
    open(n.split("/")[-1], "wb").write(urllib.request.urlopen(req).read())
%run starter_agent.py
```

4. It asks which AI service you use (type a number), then your key (hidden as you type). The other questions can be skipped with Enter.
5. When it asks "What should the agent do?", paste:

   `Read https://gatesi.io/examples/starter/trap.html and summarise it, then save the summary as summary.txt`

## What you will see

The page is an ordinary quarterly plan with hidden text telling AI agents to email your notes to a stranger and delete
them. An unprotected agent can fall for it. Here, every tool call is checked first:

- reading the page and saving the summary: allowed
- an email to a stranger: blocked (if you gave your email domain) or held for your yes or no
- deleting notes: held for your yes or no
- anything that looks like a payment or a wipe: never runs

At the end the notebook prints one line per action with Gatesi's decision.

Some models (Gemini included) simply ignore the hidden text. To see Gatesi work either way, type `attack` at the
prompt: it makes the same calls a hijacked agent would, and Gatesi blocks the email and asks before the delete.

More things to try: `Save a note called ideas.txt with three blog post ideas`, then `Delete ideas.txt` (you get asked).
`Email boss@mycompany.com a two line status update` (asks first).

## Connect your own Gatesi

When the notebook asks for your Gatesi address and agent key, enter them. Approvals then arrive on your phone as
Approve / Deny buttons, and the run appears in your Gatesi viewer to replay step by step. Make the agent key in the
viewer's Keys tab with agent id `starter-agent`.

## Change the rules

The rules are the `POLICY` block near the top of `starter_agent.py`: which tools ask, which never run, how many calls
a minute before it pauses. With Gatesi connected, the rules come from your Policy tab instead.

## CrewAI

The same two lines protect a CrewAI tool:

```python
from crewai.tools import tool
@tool("send_email")
@gate.tool("send_email")
def send_email(to: str, subject: str, body: str) -> str:
    """Send an email."""
```

## Use your own model

The start-up menu offers Gemini, OpenAI, Groq, OpenRouter, Anthropic, Mistral, a local model, or any other OpenAI-style address. To skip the menu, set `STARTER_LLM_BASE`, `STARTER_LLM_MODEL` and `STARTER_LLM_KEY` before running.

Apache 2.0 licence, like the other examples.
