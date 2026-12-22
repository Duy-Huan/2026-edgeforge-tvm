# Template and Style Notes

- Class: `IEEEtran` in `main.tex` (currently `[journal]`; the draft uses `[conference]`; decide with the venue).
- Bibliography: `refs.bib` with `\bibliographystyle{IEEEtran}`. Cite only keys that exist in `refs.bib`.
- Sections in `sections/`: abstract, introduction, methodology, experiments, conclusion, appendix. Related Work has no file yet (draft has it as its own section).
- Register: IEEE, third person, present tense for the method, past tense for experiments. Each sentence states a fact, a reason or a consequence. No unmeasured superlatives ("novel", "state-of-the-art", "significant") and no marketing wording.
- Numbers only from `02_experimental_log.md` or NotebookLM; give the baseline and the scope (geometric mean or range, which processor).
- Abstract under 200 words (draft abstract is longer).
- Notation (from the draft): row r of the input, x_rk ~ l_r + s_r q_rk, W_kn ~ w_n Q_kn, y_rn = w_n (s_r (qQ)_rn + l_r sum_k Q_kn); block Hadamard rotation of rows and its transpose on the weights.
- Terms: EdgeForge-TVM, Relax IR, QDQ, VNNI, sdot, BYOC, VLA, action chunk, LIBERO-Object, accuracy gate.
