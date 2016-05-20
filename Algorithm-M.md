Algorithm M infers the most general type of lambda terms. It is closely related to the better known [[Algorithm W]]. In this algorithm, the inferring function takes an expected type pattern as an argument. The general pattern is

    M(Γ,M,τ) = Σ

where

  * `Γ` is the context, a map from term variables to types
  * `M` is the expression for which to infer a type
  * `τ` is an expected type pattern
  * `Σ` is a substitution, a map from type variables to types

The expression's type is obtained by applying the produced substitution on the pattern.

Algorithm M is succinctly presented as

    M(Γ,x,τ) = U(τ' ⊑ τ)           if (x : τ') ∈ Γ
    M(Γ,x,τ) = U(τ'[β/α] ⊑ τ)      if (x : ∀α. τ') ∈ Γ

    M(Γ,λx. M, τ) = Σ2 ⚬ Σ1
        where Σ1 = U(α → β ⊑ τ)     ; α, β new
              Σ2 = M( {Σ1 Γ,(x : Σ1 α)} , M , Σ1 β )

    M(Γ, M N, τ) = Σ2 ⚬ Σ1
        where Σ1 = M(Γ, M, β → τ)    ; β new (temporary)
              Σ2 = M(Σ1 Γ, N, Σ1 β)
