# ## 14.5 What did we learn?

+   - We introduce the clinical trial problem to illustrate the challenges of a problem that involves active learning (there are belief state variables) while also managing a finite resource (the budget for testing patients).
+   - We illustrate three types of uncertainty: the patient enrollment process, the probability that the drug is successful, and the process of successes for individual patients.
+   - We identify two decisions: whether to stop the trial and declare success or failure, and the admission of patients into the trial.
+   - We then design three types of lookahead policies that are distinguished by how we approximate the lookahead model, and how we approximate policies in the lookahead model.

# ## 14.6 Exercises

# ### Review questions

+   - 14.1 — The state variable \(S^n\) includes beliefs about two uncertain quantities. What are these uncertain quantities, and how are beliefs about them captured in the state variable?
+   - 14.2 — Explain the three decisions that have to be made during the clinical trial.
+   - 14.3 — Explain the types of exogenous information, and how they are affected by decisions and the state of the system.
+   - 14.4 — Explain the logic of the lookahead policy called Model A, and discuss its strengths and weaknesses.
+   - 14.5 — Explain the logic of the lookahead policy called Model B, and discuss its strengths and weaknesses.
+   - 14.6 — Explain the logic of the lookahead policy called Model C, and discuss its strengths and weaknesses.