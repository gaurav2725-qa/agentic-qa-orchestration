# Agentic QA Orchestration

A Streamlit application that turns Jira tickets into requirements, edge cases,
Gherkin scenarios, and suggested Selenium step definitions using CrewAI agents.
Generated code is reviewed before being run.

## Description and workflow

**Description:** A local Streamlit and CrewAI application that turns a Jira ticket into traceable
requirements, edge cases, Gherkin scenarios, and suggested Selenium steps. Generated code is
reviewed by a person before execution.

**Workflow:**
1. Configure Jira access and the local Ollama model using the existing setup steps.
2. Submit a Jira ticket for analysis; the agents produce requirements, edge cases, Gherkin,
   and suggested step definitions.
3. Review generated scenarios and code before running any browser automation; work-in-
   progress scenarios remain excluded from CI.

**Run and validate:** After setup, start the configured local model and run
   `streamlit run app.py`. CI runs the implemented Behave scenarios against a local fixture.

## Requirements

- Python 3.11
- Ollama with the `llama3.2` model for the default local LLM configuration
- Chrome for the Behave/Selenium tests
- Jira site access for ticket analysis

## Setup

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Set `JIRA_SITE_URL`, `JIRA_EMAIL`, and `JIRA_API_TOKEN` in `.env`. The
application loads this file with `python-dotenv`; do not commit `.env`.
`GEMINI_API_KEY` is only needed if `USE_LOCAL_OLLAMA` is changed to `False` in
`agents/llm_config.py`.

Jira ticket content is untrusted input. Avoid sending confidential or
personal data to a hosted provider; switching to Gemini sends prompts to that
provider. Generated requirements, scenarios, and step definitions are drafts:
review their traceability and correctness before saving them into a test suite
or executing generated code.

## Run

Start Ollama with the configured model, then run:

```powershell
ollama pull llama3.2
streamlit run app.py
```

The GitHub Actions workflow installs the pinned direct dependencies, runs the
implemented Behave scenario(s), and uploads Allure results as an artifact. The
login scenario uses a local HTML fixture, so CI does not depend on a public demo
site or external credentials. Scenarios still under development are tagged
`@wip` and excluded from CI rather than being reported as passing.

The CI scenario does not evaluate live Jira or LLM output. Model quality and
prompt changes require a separate versioned evaluation dataset and human
review; a passing UI workflow is not evidence that generated cases are correct.
