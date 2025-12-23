# Privacy–Utility Trade-off in Code Completion

This project studies the trade-off between **privacy** and **utility** in code completion models.
The goal is to analyze how obfuscating code prompts affects the quality of generated code.

The experiment is based on the first 20 examples from the `openai/openai_humaneval` test split.

---

## Task Description

For each HumanEval example, three versions of the prompt are used:

- **Original prompt** – no obfuscation
- **Low obfuscation** – variable and argument renaming
- **High obfuscation** – function renamed, docstrings removed, minimal structure preserved

A code generation model is used to generate a completion for each prompt version,
resulting in **60 generated samples** in total.

---

## Evaluation Metrics

### Utility Score
Utility measures how similar the generated code is to the reference solution.
It is computed using the average F1 score of:
- ROUGE-1
- ROUGE-2
- ROUGE-L

Because code can have many correct implementations, ROUGE scores are generally low.
Therefore, the analysis focuses on **relative differences**, not absolute values.

### Privacy Score
Privacy is measured as the **normalized Levenshtein distance** between the obfuscated prompt
and the original prompt:
- 0.0 → no privacy (identical prompt)
- values close to 1.0 → strong obfuscation and high privacy

---

## Results

The results show a clear **privacy–utility trade-off**:

- Original prompts achieve the highest utility but no privacy
- Low obfuscation provides small privacy gains with minimal utility loss
- High obfuscation achieves strong privacy but significantly reduces utility

In some cases, low obfuscation slightly improves utility, likely due to noise reduction.

The trade-off is visualized using a scatter plot of **Privacy Score vs. Utility Score**.

<img width="529" height="409" alt="image" src="https://github.com/user-attachments/assets/93cf6859-1ae8-40f3-b378-000817168031" />

---

## Files

- `Privacy-utility trade-off.ipynb` – main Jupyter Notebook containing the experiment and analysis
- `README.md` – project description

---

## Conclusion

This experiment confirms that increasing prompt privacy leads to a decrease in code completion quality.
Low obfuscation may represent a reasonable balance between privacy and utility,
while high obfuscation should be used only when privacy is critical.

The results align with expectations and demonstrate the privacy–utility trade-off in code generation.

---

## 📞 Contact:

Andrii Kozlov - andrijkozlov96@gmail.com | https://t.me/AndrewKozz | https://www.linkedin.com/in/andrii-kozlov96
