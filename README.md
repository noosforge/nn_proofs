# The Mathematics Behind Neural Networks

A from-scratch derivation of the mathematics behind neural networks. Every proof is built from the one before it. No skipped steps.

**Live version:** [nn-proofs](https://noosforge.github.io/nn_proofs/proofs/)

## What This Is

This is the mathematics companion to a neural network library written in C.

The library is here: [neural_network_c](https://github.com/noosforge/neural_network_c).

Every formula used in the library's code has a mathematical foundation developed here. The code and the mathematics are meant to be read together.

## What It Covers

The document is organized into 15 chapters:

1. **The Beginning** — prediction, error, and the problem.
2. **The Derivative** — the limit definition, derived from first principles.
3. **The Loss** — squared error and the derivative of the loss.
4. **The Chain Rule** — derived from limits using the `Δy/Δy` trick.
5. **Gradient Descent** — why subtracting the gradient decreases the loss.
6. **Momentum** — the recurrence and its expansion.
7. **Vectors** — the dot product and why dimensions must match.
8. **Matrices and Transposes** — `XᵀG`, `GWᵀ`, and their proofs.
9. **Binomial and Combinations** — where the coefficients come from.
10. **The Number e** — compound interest, the series, and `d/dx(eˣ) = eˣ`.
11. **ReLU** — its definition, derivative, and the kink at zero.
12. **Softmax** — its definition and shift invariance.
13. **Cross-Entropy** — the logarithm derivative, product rule, quotient rule, and the gradient `P - T`.
14. **Backpropagation** — the full chain, all seven steps, and all transposes.
15. **Roadmap** — what is not yet covered.

## How to Read It

Read the chapters in order. Each chapter builds on the previous one.

Try to reproduce the reasoning on paper. Do not rush through a proof just because the final equation looks familiar.

The point is not simply to know the equation. The point is to understand why it works and how it was derived.

## Structure

```text
nn-proofs/
├── index.html              # The main page
├── script.js               # Loads the chapters
├── style.css               # Styling
└── chapters/
    ├── 01_intro.html
    ├── 02_derivative.html
    ├── 03_loss.html
    ├── ...
    └── 15_roadmap.html
```

## Local Development

The chapters are loaded using JavaScript `fetch()`, so a local server is required.

Start the server from the repository's root directory:

```bash
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Built With

- **MathJax** — mathematical notation and equation rendering.
- **Vanilla JavaScript** — chapter loading.
- **HTML and CSS** — document structure and styling.
- No frameworks.
- No build step.

## Related

- **The code:** [neural_network_c](https://github.com/noosforge/neural_network_c)
- **The handwritten notes:** Google Drive *(link to be added after uploading)*

## License

MIT
