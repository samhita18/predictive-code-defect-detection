# Predictive Code Defect Detection System

A design for a system that flags risky code while it is being written, explains why in plain English, and learns from the developer's reply.

| Application no. | Filed | Published | Status |
|---|---|---|---|
| 202641126103 | 22 October 2026 | 30 October 2026 (Journal 44/2026) | Published, not yet granted |

## The problem

Tools that check code usually follow hand-written rules. They miss bugs that break no rule, and they raise so many false alarms that developers start ignoring them. Tools that use machine learning tend to run offline on old commits, do not explain themselves, and do not learn from the team using them.

## The idea

Score each piece of code for risk while it is being written. Explain the score by pointing to the lines responsible and to similar past bugs. Then use the developer's "yes, a bug" or "no, false alarm" to decide when the model needs retraining.

```mermaid
flowchart TD
    A["Code from the editor, a pull request or a repository"] --> B["1. Read the structure<br/>syntax tree, control flow, data flow, complexity"]
    B --> C["2. Turn it into numbers<br/>code language model + graph neural network"]
    C --> D["3. Predict<br/>risk score, severity, type of bug"]
    B --> E["4. Search past bugs<br/>knowledge graph of bugs and their fixes"]
    D --> F["5. Explain in plain English<br/>which lines, why, similar bug, suggested fix"]
    E --> F
    F --> G["Developer accepts or rejects"]
    D -- "score above the project's limit" --> H["Block the merge"]
    G -- "too many false alarms" --> I["6. Retrain the model"]
    G -- "bug confirmed and fixed" --> E
    I --> D
```

### Where it sits in a developer's day

```mermaid
flowchart LR
    A["Code editor plugin"] --> G["API gateway<br/>login, rate limits, routing"]
    B["CI/CD pipeline"] --> G
    C["Code repository"] --> G
    G --> P["Processing engine<br/>the six steps above"]
    P <--> S[("Database<br/>predictions, embeddings,<br/>feedback, past bugs")]
    P --> G
    G --> D["Dashboard for the team"]
    G -- "warning beside the line" --> A
    G -- "block the merge" --> B
```

## An example

This example is made up to show the flow. It is not output from a running system.

```java
String city = findUser(id).getAddress().getCity();
```

1. The structure shows two method results used straight away, with no check for `null`.
2. The model gives a high risk score and the type "null pointer".
3. The knowledge graph finds an earlier bug with the same shape, fixed by adding a check.
4. The developer sees: *"High risk: `findUser` can return nothing here. A similar bug was fixed by checking the result first."*
5. The developer accepts or rejects it, and that answer is stored.

## The theory behind it

**Three views of the same code.** A *syntax tree* shows how the code is nested. A *control flow graph* shows every path it can take. A *data flow graph* shows where each value is set and used. A missing null check is hard to see in plain text, but in the last two graphs it is a path from "may be empty" to "is used".

**Complexity.** Cyclomatic complexity counts the independent paths through a function: $M = E - N + 2$, where $E$ is the number of edges and $N$ the number of nodes in its control flow graph. More paths mean more places to go wrong.

**Embeddings.** A code language model uses self-attention to relate every token to every other one, so a variable declared 50 lines earlier still affects how its use is read. The result is one vector per function.

**Graph neural network.** Each node repeatedly collects information from its neighbours and updates itself. After a few rounds it describes its surroundings, and pooling all nodes gives one vector for the graph. The two vectors are joined, so the model sees both meaning and structure.

**Ensemble score.** Each model gives a probability and the final risk is their weighted sum, $risk = \sum_i w_i \, p_i$, with weights learned in training. Limits on this score give low, medium or high severity.

**Explanation.** Additive attribution splits a score into parts: $score = base + \sum_j \phi_j$, where $\phi_j$ is what feature $j$ added or removed. Each feature remembers the lines it came from, so the largest parts point back to code.

**When to retrain.**

$$\text{false-alarm rate} = \frac{\text{rejected warnings}}{\text{accepted} + \text{rejected warnings}}$$

This is measured over a recent window, and retraining starts when it passes a limit. New settings are kept only if they pass a check on data the model was not trained on. The application calls this the false positive rate; in statistics, this ratio is usually called the false discovery rate.

## Why each part is there

| Part | Why it is needed |
|---|---|
| **Syntax tree, control flow and data flow** | Text alone does not show that a variable can be empty on one path. These graphs do. |
| **Code language model and graph neural network** | The first captures meaning (names, usage); the second captures structure (what connects to what). Their outputs are joined. |
| **Several models with weighted votes** | A syntax classifier, a graph model and a model of commit history make different mistakes, so combining them is safer than trusting one. |
| **Knowledge graph of past bugs** | Bugs are points and fixes are links, so a new piece of code can be matched to an old bug and to how it was solved. |
| **Feature attribution (the idea behind SHAP)** | Splits the score into the share each feature contributed, then maps the biggest shares back to line numbers. |
| **Retraining on the false-alarm rate** | Retraining starts when rejected ÷ answered predictions passes a set limit, not on a fixed calendar. |

## What is claimed

The main claim covers the whole chain working together: structure → embeddings → risk score and severity → match against stored past defects → plain-language explanation → retraining from developer feedback. The dependent claims add the details: the parsers, the transformer model, the ensemble with a graph neural network, the graph of bugs and fixes, line-level attribution, the false-alarm trigger and the merge block.

The parts exist separately in earlier work. What the application presents as new is the combined pipeline.

## Limits

- The specification describes a design. It reports no accuracy figures.
- Feedback can mislead the model: a rejected warning may still have been a real bug.
- A new project has few past bugs, so the knowledge graph starts out nearly empty.
- The specification puts the graph model, language model and explanation in one pipeline, so speed inside an editor would need testing.

## About this repo

This is a plain-language explanation of a published patent application, with diagrams drawn for this page. It holds no implementation, test results or patent documents. I am one of four named inventors; the applicant is Vellore Institute of Technology, Chennai. The official text can be looked up by application number on the [Indian patent search](https://iprsearch.ipindia.gov.in/PublicSearch/).

[LinkedIn](https://linkedin.com/in/harisamhita) · hari.samhita18@gmail.com
