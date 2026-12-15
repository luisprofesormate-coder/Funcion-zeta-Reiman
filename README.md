# Funcion-zeta-Reimann
Que es la funcion zeta Reimann

  ζ(s)= _(n=1) ^∞  (1/n^s )    ℜ(s)>1
Producto Euler (sobre primos)
  ζ(s)= Π_(p primo)  (1/(1−p^(−s) ))

  

import Mathlib

open Complex

-- Valores conocidos
example : riemannZeta 0 = -1 / 2 := riemannZeta_zero

example : riemannZeta 2 = (π : ℂ) ^ 2 / 6 := riemannZeta_two

-- Serie de Dirichlet válida para Re(s) > 1
example (s : ℂ) (hs : 1 < s.re) :
    riemannZeta s = ∑' n : ℕ, 1 / (n : ℂ) ^ s :=
  zeta_eq_tsum_one_div_nat_cpow hs

-- Diferenciable en todo s ≠ 1
example (s : ℂ) (hs : s ≠ 1) : DifferentiableAt ℂ riemannZeta s :=
  differentiableAt_riemannZeta hs

-- No se anula en Re(s) ≥ 1
example (s : ℂ) (hs : 1 ≤ s.re) : riemannZeta s ≠ 0 :=
  riemannZeta_ne_zero_of_one_le_re hs

def RiemannHypothesis : Prop :=
  ∀ s : ℂ, riemannZeta s = 0 → (¬ ∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2 def RiemannHypothesis : Prop :=
  ∀ s : ℂ, riemannZeta s = 0 → (¬ ∃ n : ℕ, s = -2 * (n + 1)) → s ≠ 1 → s.re = 1 / 2
