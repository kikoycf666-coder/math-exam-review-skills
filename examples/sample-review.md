# Synthetic review session

Everything below is newly written for an imaginary course. The source note, student attempt, feedback, and problem are fictional; no real course document is reproduced.

## Source note (N1)

For a constant-coefficient linear ODE, first solve the homogeneous equation. If an exponential forcing term is already a homogeneous solution, a plain exponential trial for the particular solution repeats that solution. Try a factor of `t` and check by substitution.

## Student attempt (A1)

Problem: solve `y'' - 4y' + 3y = e^(3t)` with `y(0) = 0`, `y'(0) = 0`.

1. Characteristic equation: `r² - 4r + 3 = (r - 1)(r - 3) = 0`.
2. Homogeneous solution: `y_h = C₁e^t + C₂e^(3t)`.
3. Particular trial: `y_p = Ae^(3t)`.
4. “I cannot determine A, so the problem has no solution.”

## Review response

**Evidence:** N1 explicitly covers exponential resonance. A1 shows the student can find the homogeneous roots but needs to revisit the particular-solution choice. This single attempt does not establish performance on other ODE topics.

**First incorrect step:** line 3. `e^(3t)` is already in `y_h`, so the differential operator sends `Ae^(3t)` to zero for every `A`. The failed trial does not mean the ODE has no solution.

Use `y_p = A t e^(3t)`. Its derivatives are `y_p' = A(1+3t)e^(3t)` and `y_p'' = A(6+9t)e^(3t)`. Substitution gives

`y_p'' - 4y_p' + 3y_p = A[(6+9t)-4(1+3t)+3t]e^(3t) = 2Ae^(3t)`.

Thus `A = 1/2`, and `y = C₁e^t + C₂e^(3t) + (t/2)e^(3t)`. The initial conditions yield `C₁+C₂=0` and `C₁+3C₂+1/2=0`, so `C₁=1/4`, `C₂=-1/4`.

**Checked solution:** `y(t) = (1/4)e^t + (t/2 - 1/4)e^(3t)`. It satisfies both initial conditions; the substitution above verifies the forcing term, while each homogeneous term contributes zero.

**Recognition cue:** if the forcing is a homogeneous mode, the plain trial collides with `y_h`. Adjust the trial or use another valid course method, then substitute to verify.

**New practice variation, created here:** Solve `z'' - 4z' + 3z = e^t` with `z(0)=0` and `z'(0)=0`. The forcing now matches the other homogeneous mode. If the learner asks for answers immediately, include the checked solution `z(t) = (t/(-2) - 1/4)e^t + (1/4)e^(3t)`; otherwise hold it for their attempt.
