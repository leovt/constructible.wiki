Let B be a field, let r ∈ B a non-square element of B (i.e. ∄ x ∈ B: x² = r)

Let F = B[√r] a the quadratic extension of B containing the square root of r.

##Aim
Given a number R ∈ F find its square root X or proove that R admits no square root.
We assume that it is possible to take square roots in the field B.

##Algorithm
Write R = a + b√r with a, b ∈ B.

Let m = a² - b²r. Note that m ∈ B.

If m has no square root in B, then R has no square root in F.

Otherwise let n = √m

If (n+a)/2 has a square root u in B then X = u + b/(2u) √r is the square root of R.

If (n+a)/(2r) has a square root v in B then X = b/(2v) + v√r is the square root of R.

Otherwise R has no square root in B.


## Correctness
Assume X = u + v√r and R = a + b√r = X².

(u + v√r)² = u² + v²r + 2uv√r 

therefore

a = u² + v²r and

b = 2uv

###Claim 1
If m has no square root in B, then R has no square root in F.

###Proof 1
We proove the converse: if R has a square root in F (i.e. X as above) then m has a square root in B.

m = a² - b²r = (u² + v²r)² - (2uv)² = (u⁴ + v⁴r² - 2u²v²r) = (u² - v²r)². ∎


