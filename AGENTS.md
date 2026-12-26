# Course guidelines

This repository contains the self-improving agent example for an agents course, using LangSmith. The goal is to teach students evaluation first (a gold set, evaluators, LLM-as-a-Judge) and then a simple improvement loop. Students open the notebooks in Google Colab straight from this GitHub repository.

- Keep the examples simple, clear, and focused on the mechanism being taught.
- Always generate the code as a Google Colab-compatible Jupyter notebook (`.ipynb`), in Python, with all code inline and outputs cleared. Include any setup and dependency installation (`%pip install ...`) needed to run it in Colab. Do not add Python helper files or scripts.
- Read keys from Colab secrets (`from google.colab import userdata`) and set them as environment variables. Never print or commit keys. The repository is public.
- The examples live in `data/brightloop-emails.csv` (ASCII, UTF-8 without BOM): 16 `train` rows and 8 `holdout` rows. The LangSmith dataset is named `brightloop-emails`.
- The support lead follows rules that are not written in the store policy. Students and the improvement loop are meant to discover them from the replies, so don't spell them out in this repository.
- The code that creates the dataset also appears on a lecture slide. If it changes, say so, so the slide can be updated.
- Keep a prompt for each notebook in `prompts/<notebook-name>.txt`, in step with the notebook: when the notebook changes, update its prompt.
- Keep `README.md` listing every notebook with an "Open in Colab" link of the form `https://colab.research.google.com/github/ronihorowitz/self-improving-agent/blob/main/<notebook>.ipynb`.
- Always commit completed code changes and push them to the remote GitHub repository (`origin`, branch `main`), so Colab picks up the latest version.
