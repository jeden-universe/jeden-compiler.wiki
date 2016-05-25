The category of terms is the structure

  * objects are classes of closed typeable terms, categorized by a type
  * morphisms are closed typeable lambda terms tagged with a Hom-class `λx. M : Hom(X,Y)`
  * identity on object `X` is the morphism `λx. x : Hom(X,X)`
  * composition of morphisms `f : Hom(A,B)` and `g : Hom(B,C)` is given by `λg f x. g (f x) : Hom(A,C)`

Type substitution constitutes an endofunctor. Given the morphism `f : Hom(A,B)` and a substitution `Σ`, `f : Hom(Σ A,Σ B)` is also a morphism of the category. Substitution preserves compositions.

The category is _closed_. Both objects and morphisms are closed typeable terms. The closed structure is given by

  * internal hom functor

        [-,-] : C^op × C → C
        [X,Y] ↦ (X → Y)
        [g : Z → Y, f : X → Z] ↦ g ⚬ f : X → Y

  * unit object `id : a → a`