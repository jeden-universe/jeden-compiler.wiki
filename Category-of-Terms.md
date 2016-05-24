The category of terms is the structure

  * objects are (pointless) types
  * morphisms are typed closed lambda terms
  * identity on object `X` is the morphism `λx. x : X → X`
  * composition is given by a morphism `λg f x. g (f x) : (b → c) → (a → b) → a → c`

There is subtlety in the interpretation of type variables, clarified by the notion of _typing scope_. Variables belonging to the same typing scope are said to be _related_. Two related variables of the same name refer to the same type. Variables belonging to different typing scopes are _unrelated_. Two unrelated variables of the same name refer to different types.

The category is _closed_, with structure

  * internal hom functor

        [-,-] : C^op × C → C
        [X,Y] ↦ (X → Y)
        [g : Z → Y, f : X → Z] ↦ g ⚬ f : X → Y

  * unit object `id : a → a`