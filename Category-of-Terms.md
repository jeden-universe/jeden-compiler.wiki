The category of terms is the structure

  * objects are (pointless) types
  * morphisms are typed closed lambda terms
  * identity on object `X` is the morphism `λx. x : X → X`
  * composition is given by a morphism `λg f x. g (f x) : (b → c) → (a → b) → a → c`

The category is _closed_, with structure

  * internal hom functor

        [-,-] : C^op × C → C
        [X,Y] ↦ (X → Y)
        [g : Z → Y, f : X → Z] ↦ g ⚬ f : X → Y

  * unit object `id : a → a`