Algorithm C infers the type of lambda expressions. It is closely related to [[Algorithm W]] and [[Algorithm M]].

The general pattern is

    C(Γ,M) = Δ ⊦ τ

where

  * `Γ` is a context, a map from term variables to typings
  * `M` is the expression for which to infer the type
  * `Δ ⊦ τ` is a typing, wherein
    - `Δ` is map from term variables to (monomorphic) types
    - `τ` is the inferred type

The produced typing contains the type of all free variables of the supplied expression. This makes it easier to produce better error messages if the expression is not typeable.

Algorithm C is succinctly presented as

    C(Γ,x) = (x : α) ⊦ α  ; α new         if x ∉ dom(Γ)
           = inst (Δ ⊦ τ)                 if Γ(x) = Δ ⊦ τ

    C(Γ,λx. M) = Δ \ x ⊦ τ' → τ           if x : τ' ∈ Δ
               = Δ ⊦ α → τ'               if x ∉ dom(Γ)
        where Δ ⊦ τ = C(Γ,M)

    C(Γ, M N) = Δ ⊦ τ
        where Δ1 ⊦ τ1 = C(Γ,M)
              Δ2 ⊦ τ2 = C(Γ,N)
              Σ = U(τ2 → β ⊑ τ1)   ; β new (temporary)
              Δ = Δ1 ⊔ Σ Δ2
              τ = Σ β

This algorithm introduces two new operations. Instantiating a typing means coherently refreshing all its enclosed variables. Unification of typings succeeds only if their intersection agrees. The result is the union of the typings.

In the absence of `let` constructs, the context `Γ` always remains empty.