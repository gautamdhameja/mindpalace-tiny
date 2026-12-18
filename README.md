# MindPalace-tiny

A tiny GPT (4.8M parameters) trained from scratch on the nine Sherlock Holmes books, one character at a time, locally on a MacBook.

## Files

- `mind-palace-clean.ipynb`: the full pipeline: data, tokenizer, model, training, generation
- `mindpalace.ipynb`: the step-by-step build, including the bigram baseline
- `mind_palace.pt`: trained weights (20,000 steps, validation loss 1.21)

## Run

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Open `mind-palace-clean.ipynb` and run every section except 5 (training) to generate text from the saved weights. The books are downloaded from Project Gutenberg on the first run.

## License

MIT. The Sherlock Holmes texts come from Project Gutenberg and are not part of this repository.
