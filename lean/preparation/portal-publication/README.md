# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Largest numbers whose squares use only digits greater than five

## Original statement

    For each positive integer $d$, let $a(d)$ be the largest $d$-digit positive integer whose square uses only the decimal digits $6,7,8,9$, when such an integer exists.
    
    For every integer $n\ge5$, do both maxima exist with
    
    $$a(2n)=100^n-\frac{5\cdot10^n+1}{3},\qquad a(2n+1)=10a(2n)+6\,?$$

## Source or original work

    Zhining Yang proposed the pattern and gave the odd formula. Jinyuan Wang corrected the even formula and raised the question of maximality in December 2024. N. J. A. Sloane made the common threshold explicit in January 2025.

## Definitions and assumptions

    For each positive integer $d$, consider integers $x$ with $10^{d-1}\le x<10^d$. Use the usual decimal expansion of $x^2$ without leading zeros.
