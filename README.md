# Largest numbers whose squares use only digits greater than five

## Original statement

For each positive integer $d$, let $a(d)$ be the largest $d$-digit positive integer whose square uses only the decimal digits $6,7,8,9$, when such an integer exists.

For every integer $n\ge5$, do both maxima exist with

$$a(2n)=100^n-\frac{5\cdot10^n+1}{3},\qquad a(2n+1)=10a(2n)+6\,?$$

## Source or original work

Zhining Yang proposed the pattern and gave the odd formula. Jinyuan Wang corrected the even formula and raised the question of maximality in December 2024. N. J. A. Sloane made the common threshold explicit in January 2025.

## Definitions and assumptions

For each positive integer $d$, consider integers $x$ with $10^{d-1}\le x<10^d$. Use the usual decimal expansion of $x^2$ without leading zeros.

[Portal preparation and Lean input](lean/preparation/portal-publication/README.md)

## Original paper

Zhining Yang on the largest decimal numbers whose squares use only six through nine

https://raw.githubusercontent.com/oeis/oeisdata/539e9c691cf8155b3c1aee211f57bd15f6acab75/seq/A379/A379603.seq

Paper 6b2fd7ad1b6c6097ddeda73b / 3 / root

SHA-256: e6e395d61b0405c8537fba27516de8e7033360d6e0cb6335a46e6a6610358e94

Zhining Yang, OEIS A379603, revision twenty-nine, lines five through eight, the joint conjecture on maxima for even and odd lengths.

%N A379603 a(n) is the largest n-digit number whose square contains only digits greater than 5.
%F A379603 Conjecture: It appears that for all n >= 5,
%F A379603 a(2*n) = 100^n - (5*10^n + 1)/3, and
%F A379603 a(2*n + 1) = 10*a(2*n) + 6.
