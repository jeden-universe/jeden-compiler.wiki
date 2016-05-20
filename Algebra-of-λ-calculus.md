Expressing a type of lambda terms in the pointless type system boils down to defining eliminators. Lambda terms have complex eliminators. They eliminate into a tuple of type `(Δ t, t)` where

  * `Δ t` is a map from variables to type `t`; `dom(Δ)` represents the set of free variables of the second member of the tuple
  * `t` is the target type

Eliminating a lambda-term requires three eliminators:

  * `var : Var → (Δ t,t)`
  * `lam : Var → (Δ t,t) → (Δ t,t)`
  * `app : (Δ t,t) → (Δ t,t) → (Δ t,t)`

satisfying the following set of equations

    app (lam x (var x)) n = n
    app (lam x (var y)) n = var y