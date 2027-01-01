# Self-improving agent: evaluation and improvement with LangSmith

Examples for the agents course. A support agent of **Brightloop Electronics**, an invented electronics store, answers customer emails. We decide what a good answer is, measure the agent against it in LangSmith, and use the measurement to improve the agent.

## Running in Google Colab

Add these secrets in Colab (the key icon in the left sidebar) and give the notebook access to them:

- `LANGSMITH_API_KEY` (create one at https://smith.langchain.com, under Settings → API Keys)
- `OPENAI_API_KEY` (needed from the second notebook on)

## Notebooks

| Notebook | What it shows | |
|---|---|---|
| [1-upload-examples.ipynb](1-upload-examples.ipynb) | Create a LangSmith dataset from a CSV file: 24 customer emails with the support lead's action and reply, split into `train` (16) and `holdout` (8). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/self-improving-agent/blob/main/1-upload-examples.ipynb) |
| [2-first-experiment.ipynb](2-first-experiment.ipynb) | Run the support agent on the 16 `train` emails with `evaluate`, and check its actions against the support lead's with a code evaluator. The result is the baseline score. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/self-improving-agent/blob/main/2-first-experiment.ipynb) |
| [3-improve-with-code.ipynb](3-improve-with-code.ipynb) | Improve the agent's prompt in a loop: a model reads the emails the agent got wrong and writes a new prompt, and the prompt is kept only if the score goes up. At the end, a check on the `holdout` emails. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronihorowitz/self-improving-agent/blob/main/3-improve-with-code.ipynb) |

## Files

- `data/brightloop-emails.csv`: the examples, with the columns `email`, `action`, `reply` and `split`. You can also import it by hand in LangSmith, under **Datasets & Experiments**.
- `prompts/`: the prompt that builds each notebook.
- `AGENTS.md`: guidelines for coding agents working on this repository (`CLAUDE.md` points to it).

The store, the customers and the emails are invented for teaching.
