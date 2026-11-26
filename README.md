# Perplexity Explorer

An interactive, browser-based introduction to language-model perplexity. The page has a Vice City inspired sunset look and keeps its HTML, CSS, and JavaScript together in `index.html`.

## Try it

1. Open [`index.html`](index.html) in a modern browser.
2. Type a sentence or choose one of the examples.
3. Select **Calculate perplexity**. The first run downloads Transformers.js and the DistilGPT-2 model, so it needs an internet connection and may take a little while.

If your browser blocks JavaScript modules when opening a local file, open this folder with a static preview tool such as VS Code Live Server. The project does not need a backend or a build step.

## Explore

- **Token probabilities:** See the probability the model assigned to each token, its inverse, and its surprise in bits. The least likely token is highlighted.
- **Next-token predictions:** Compare the model's eight most likely continuations.
- **Compare sentences:** Score two sentences with the same model and tokenizer, then expand either result to inspect its tokens.
- **Guided lesson:** Open the short guide for an explanation of tokenization, prediction, surprise, and fair comparisons.
- **Try it by hand:** Change sample probabilities or enter your own. These calculations are marked as simulated and do not come from the model.

## How the score works

For each token, the model estimates its probability `P` given the tokens before it. Perplexity is the geometric mean of `1 / P`:

```text
perplexity = exp(average(-ln(P)))
```

A low-probability token is more surprising and raises the score. Perplexity depends on the model and its tokenizer, so compare sentences scored by the same setup.

## Model and limits

- Model: [`Xenova/distilgpt2`](https://huggingface.co/Xenova/distilgpt2)
- Runtime: [Transformers.js v3](https://huggingface.co/docs/transformers.js)
- The model runs in the browser. There is no API key, backend, framework, or package-install step.
- DistilGPT-2 supports 1,024 positions. The page adds one start marker, leaving room for up to 1,023 text tokens. [Model configuration](https://huggingface.co/Xenova/distilgpt2/blob/main/config.json)

## Files

```text
index.html   The complete interactive app
README.md    This guide
```
