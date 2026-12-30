# Data Analyst Agent

An AI agent that answers questions about a CSV file: it writes pandas code,
runs it, reads the result and corrects itself on errors.
Runs fully locally with Ollama, no API key.

![Dataset and question](docs/interface-clair1.png)
![Agent steps and answer](docs/interface-clair2.png)

## Features
- Natural-language questions on your own CSV or a sample dataset
- Self-correction loop, limited to 6 steps
- Code executed in a separate subprocess with a 20 s timeout
- Consistency check between the code output and the final answer
- Streamlit interface showing the generated code at each step

## How it works
1. The model receives the question and the CSV schema.
2. It writes a Python code block, which is extracted and executed.
3. The result or error is sent back to the model.
4. An answer is accepted only if the last execution succeeded.

Code blocks are used instead of native tool calling, which was unstable with
a quantized 7B model in my tests.

## Evaluation
`qwen2.5:7b` on the Superstore dataset (9,994 rows):

| Configuration | Dev (31) | v3 (10) | Final (10) | Total |
|---|---|---|---|---|
| Baseline | 31/31 | 7/10 | 9/10 | 47/51 |
| With extra rules and consistency check | 30/31 | 9/10 | 10/10 | 49/51 |

The improvements were designed after observing failures on these same sets,
so 49/51 is optimistic. Full analysis (in French): [docs/EVALUATION.md](docs/EVALUATION.md).

## Limitations
- The subprocess is **not a security sandbox**: generated code can read files.
  Do not use it with untrusted input.
- Code that runs but answers the wrong question is not detected.
- Small evaluation sets, a single dataset, one run per model.

## Getting started
```bash
git clone https://github.com/Eyaajmi/data-analyst-agent.git
cd data-analyst-agent
conda create -n agent-data python=3.12
conda activate agent-data
pip install -r requirements.txt
ollama pull qwen2.5:7b
streamlit run app.py
```

To reproduce the evaluation, download `Sample - Superstore.csv` from Kaggle
into `data/`, then:

```bash
python -c "import pandas as pd; pd.read_csv('data/Sample - Superstore.csv', encoding='latin-1').to_csv('data/superstore.csv', index=False)"
python evaluate.py qwen2.5:7b          # dev set
python evaluate.py qwen2.5:7b final    # final set
python evaluate.py qwen2.5:7b v3       # v3 set
```

## Next steps
- Independent question set
- Docker-based code execution
- Online demo
