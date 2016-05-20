The category of types is the following structure

  * objects are pointless types, categorized by the set of their free variables
  * morphisms are substitutions, maps from type variables to types, each defining a unique function from type to type
  * identity morphisms are represented by identity substitutions over a given set of free variables
  * composition of morphisms follows from composition of substitutions

The morphisms define a pre-order, denoted `s ⊑ t`, with the meaning that “type `s` is more general than type `t`”, or equivalently that “type `t` is more specific than type `s`”. Type `s` of more general than `t` if and only if there exists a morphism from `s` to `t`.

    s ⊑ t ⟺ ∃ m : Hom(fv(s),fv(t)). m(s) = t

It follows that every type is more general than itself, by the existence of identity morphisms. Two types are _equivalent_ if and only if each is more general than the other.

    s ≍ t ⟺ s ⊑ t ∧ t ⊑ s

The coproduct of two types `s ∪ t` is defined as the smallest type `u` such that `s ⊑ u` and `t ⊑ u`. If such a coproduct exists, then we say that `s` and `t` are _unifyable_.

The product of two types `s ∩ t` is defined as the largest type `p` such that `p ⊑ s` and `p ⊑ t`. The product always exists since an initial object satisfies both requirements and the product `p` is more general than an initial object.

Generalized unification is represented by a function `U(-)`, where the body is a binary relation over types. Unification produces morphisms, _i.e._, type substitutions. The substitutions produced depend on the relation that requires proving.

  * `U(s ⊑ t)` is witnessed by a single morphism `m : s ↦ t`
  * `U(s ≍ t)` is witnessed by two morphisms `m : s ↦ t, n : t ↦ s`
    such that `m ⚬ n = id` and `n ⚬ m = id`
  * `U(s ∪ t)` is witnessed by two morphisms `m : s ↦ u` and `n : t ↦ u`
  * `U(s ∩ t)` is witnessed by two morphisms `m : p ↦ s` and `n : p ↦ s`
    and a morphism `p : 0 ↦ p`, where `0` is an initial object
