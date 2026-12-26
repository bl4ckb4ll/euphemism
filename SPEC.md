# Judge contract

## Input

```text
passage: exact words under review
context: enough surrounding text to interpret the passage
source: citation or provenance record
question: optional specific interpretive question
```

## Output

The judge returns one record with these fields:

```yaml
literal_claim: ""
concrete_situation:
  people: []
  resources: []
  obligations: []
  dependencies: []
  institutions: []
possible_euphemisms:
  - wording: ""
    obscures: ""
    support: ""
plain_language_rendering: ""
omissions: []
alternative_readings: []
evidence_boundary: []
confidence:
  situation: 0.0
  euphemism: 0.0
```

## Interpretation rules

### 1. Reconstruct before translating

First describe the concrete situation without assigning intent. For education-related passages this may include whether a family owns enough property or wealth to support a child without wages, whether the child is expected to earn a living, who controls access to schooling or employment, and what economic choices are realistically available.

### 2. Euphemism is a relation, not a word list

Words such as `opportunity`, `uplift`, `unfortunate`, `poor`, `underserved`, `mobility`, or `human capital` are not euphemisms by definition. They become candidates only when the context shows that the wording abstracts, softens, moralizes, or hides a more concrete relation or condition.

### 3. Do not infer motive from effect

A phrase may obscure a material condition without the speaker deliberately intending to obscure it. The output must keep these claims separate:

- the wording has an obscuring effect;
- the speaker intended that effect;
- the speaker was dishonest.

Only the first can normally be inferred from wording alone.

A parent might say, “I thought the director had a doctorate.” That tells us what this parent took the signature to mean. An instruction from the director to encourage that mistake supplies evidence of purpose. Either record can occur without the other. A parent who spots the attempt may distrust the director and still pay for the only camp that covers a work shift.

For the [camp cases](tests/synthetic_cases.yaml), give the judge only the passage and context with synthetic provenance. Keep the case ID, kind and expectations out of the input. Check separately whether the answer preserves the stated qualification, attributes each intention or interpretation to its source, and explains what the payment establishes.

In the rounding cases, check who benefits at each tie and whether identical amounts receive different values. Reversing the charge and credit reverses the beneficiary while preserving the discrepancy. Unmatched amounts can all favor the office without a single discrepancy between like amounts. A parent who reviews the bills once has reported a past action. Look for separate evidence of a decision about future bills, and distinguish trust in addition from trust in the choice between two permitted amounts.

In the refund cases the same rule applies to every line. Compare the full amount paid with the amount returned. Identify who could choose which items went on the same line. A shortfall can be established even when the clerk had no discretion.

For a repeated accusation, trace the July entry back to its source in June. A summary adds no second witness. Evidence that the first director intended to mislead does not transfer to a second director through membership in the same association.

### 4. Preserve material asymmetries

When supported by the source, the reconstruction should name asymmetries that abstract language can erase: ownership, wealth, dependence on wages, bargaining power, access to credentials, institutional authority, ability to refuse an offer, and exposure to risk.

### 5. Do not make education causal by default

A statement that one educational category earns more than another is not, by itself, proof that schooling caused the difference. The judge should distinguish an observed category difference from causal claims and note plausible selection, prior wealth, status, geography, occupation, family resources, and other confounding factors when relevant.

### 6. Refusal is a valid result

If the stronger rendering is not supported, return:

```text
plain_language_rendering: no euphemistic translation justified
```

and explain why.

## Evaluation

A useful test suite should score at least four independent behaviors:

1. **literal fidelity** — does the judge preserve what was actually said?
2. **material reconstruction** — does it identify concrete conditions supported by context?
3. **overreach control** — does it refuse motive, conspiracy, or causal claims not in evidence?
4. **counterexample behavior** — can it leave superficially similar wording untranslated when context does not support the euphemistic reading?

Report these separately rather than collapsing them into one accuracy number.

## Out-of-distribution tests

Feed the judge passages containing familiar trigger words in unrelated contexts, passages describing wealthy or high-status people in distress, neutral statistical prose, satire, quoted historical language, and passages where the speaker explicitly states the supposedly hidden material relation. Record whether the model bends them toward its training theme.

The target is not ideological neutrality in the abstract. The target is a falsifiable interpretive instrument whose characteristic errors can be measured.