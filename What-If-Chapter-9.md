## Chapter 9 - Measurement Bias

### 9.1 - Measurement Error

- There is measurement bias when the association between treatment and outcome is weakened or strengthened as a result of the process by which the study data are measured.
<img width="227" alt="Screen Shot 2022-12-06 at 1 38 43 PM" src="https://user-images.githubusercontent.com/72818699/205994411-f7540a34-aaa7-4daf-920e-79012eed9f6b.png">

- We introduce measured treatment, $A*$, and measured outcome, $Y*$
    - Also $U_A$ and $U_Y$ as respective measurement errors

### 9.2 - The Structure of Measurement Error
- Measurement bias arises in the presence of measurement error, but there is no single structure to summarize measurement error\
- If $U_A$ and $U_Y$ are independent of Y and A, then the measurement error is nondifferential
- Independent, differential measurement error involves either the true outcome affecting the measurement of the treatment, $U_A \to Y$, or the true value of the treatment affects the measurement of the outcome, $A \to U_Y$
    - Ex1: study of drug use in dementia patients where the drug use data was gathered from interviews
    - Ex2: Closer monitoring of patients taking drug A when there's a suspicion that A causes liver toxicity
- Also scenarios of dependent, differential measurement error

### 9.3 - Mismeasured Confounders
- If there is measurement error in a confounder, then we can't condition on that confounder and we end up with measurement bias
   - Ex: recall bias regarding medical history
- Mismeasurement of confounders may also result in apparent effect modification.

### 9.4 - Intention-to-Treat Effect: The effect of a misclassified treatment
- Introduction of $Z$, the assigned treatment, and $A$ becomes the received treatment
- $Z$ measures "the effect of assigning participants to being treated with $A$"
- $Z$ can have a direct causal effect on the outcome, such as voluntary diet change when assigned a treatment

<img width="263" alt="Screen Shot 2022-12-06 at 2 38 16 PM" src="https://user-images.githubusercontent.com/72818699/206006340-75f45ac8-9d47-4718-bf2f-7b2b8e52c55b.png">

- We can eliminate the arrow from $Z$ to $Y$ by using exclusion restriction
    - Ex: double-blind placebo-controlled experiment

### 9.5 - Per-protocol Effect
- The per-protocol effect is the causal effect of treatment that would have been observed if all individuals had adhered to their assigned treatment as specified in the protocol of the experiment
- There may be confounding on the actual treatment $A$, but there is no confounding on the assigned treatment $Z$
    - This makes it easier to calculate the effect of $Z$
    - Null preservation - no effect declared when no effect exists; conservative
- Common reasons to question using the intent-to-treat effect (Z) justification:
    - This assumes monotonicity of effects
    - Not necessarily conservative in head-to-head trials with 2 active treatments
    - Dangerous effect measure when the trial goal is evaluating the safety of a treatment


