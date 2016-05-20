Algorithm W is the most well-known for Hindley-Milner style type inference. For alternatives, consult [[Algorithm M]] and [[Algorithm C]].

The inferring function of Algorithm W has the pattern

    W(Γ,M) = (Σ,τ)

where

  * `Γ` is a context, a map from term variables to types
  * `M` is the expression for which to infer a type
  * `Σ` is a substitution, a map from type variables to types
  * `τ` is the produced type

The algorithm is succinctly presented as

    W(Γ,x) = (0,τ)             if (x : t) ∈ Γ
    W(Γ,x) = (0,τ[β/α])        if (x : ∀α. t) ∈ Γ

    W(Γ,λx. M) = (Σ, Σα → τ)
        where (Σ,τ) = W( [Γ,x:α] , M )   ; α new

    W(Γ,M N) = (Σ ⚬ Σ2 ⚬ Σ1, Σ β)
        where (Σ1,τ1) = W(Γ,M)
              (Σ2,τ2) = W(Σ1 Γ,N)
              Σ = U(Σ1 τ1 ⊑ τ2 → β)  ; β new (temporary)

    W(Γ,M[N/x]) = (Σ ⚬ Σ2 ⚬ Σ1, Σ β)
        where (Σ1,τ1) = W(Γ,λx.M)
              (Σ2,τ2) = W(Σ1 Γ,N)
              Σ = U(Σ1 τ1 ⊑ τ2 → β)  ; β new (temporary)

A seldom (or never?) appreciated fact is that the required unifications are asymmetric. Types are always unified from a more general type (which variables will become the source of the produced substitution) to a more specific type. The notation used here reflects that fact.

#### References
The presentation is heavily inspired from

  - Compositional Type Checking, Dr. Gergő Érdi, Eötvös Loránd University