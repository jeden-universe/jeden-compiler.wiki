The inferring function of Algorithm W has the pattern

    W(Γ,M) = (Σ,τ)

where

  * `Γ` is a context, a map from term variables to types
  * `M` is the expression for which to infer a type
  * `Σ` is a substitution, a map from type variables to types
  * `τ` is the type

The algorithm is succinctly presented as

    W(Γ,x) = (0,τ)             if (x : t) ∈ Γ
    W(Γ,x) = (0,τ[b/a])        if (x : ∀a. t) ∈ Γ

    W(Γ,λx. M) = (Σ, Σβ → τ)
        where (Σ,τ) = W( [Γ,x:β] , M )   β new (temporary)

    W(Γ,M N) = (Σ ⚬ Σ2 ⚬ Σ1, Σ β)
        where (Σ1,τ1) = W(Γ,M)
              (Σ2,τ2) = W(Γ,Σ1 M)
              Σ = U(Σ1 τ1 ⊑ τ2 → β)  β new (temporary)