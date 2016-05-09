Jeden Core is based on lambda calculus. In the actual implementation, most objects are actually _closures_, closed lambda-terms that have been partially applied.

A closure is denoted as a lambda-term enclosed in curly brackets. For example, the function `pair`, with explicit closures, becomes

    pair := \x y. { \f. f x y }[x,y]

meaning that it takes two arguments and produces a closure.  All values are closures, i.e., records with a lambda-term as head term. The type system also has explicit notation for closures. The type of pairs is denoted

    a * b ::= { (a -> b -> t) -> t }[a,b]

Closures can be applied just like any lambda-term. Eliminators are also closures

    split :: (a -> b -> t) -> a * b -> t
    split := \f. { \p. p f }[f]

