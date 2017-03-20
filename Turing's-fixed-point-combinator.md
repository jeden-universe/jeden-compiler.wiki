Let us define the _Turing fixed point combinator_ `Θ` by

    A = λx y. y (x x y)
    Θ = A A

then `Θ F` is a fixed point of any lambda term `F`.

_Proof._

    N = Θ F
      = A A F
      = (λx y. y (x x y)) A F
      = F (A A F)
      = F (Θ F)
      = F N

A recursive definition can be found

    Θ = A A
      = (λx y. y (x x y)) A
      = \y. y (A A y)
      = \y. y (Θ y)

that shows that `Θ F` beta-reduces to `F (Θ F)`.

The Turing combinator is useful for comparing terms of types having an identity principle.
