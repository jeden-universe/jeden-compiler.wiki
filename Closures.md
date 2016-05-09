Jeden Core is based on lambda calculus. In the actual implementation, most objects are actually _closures_, closed lambda-terms that have been partially applied.

A closure is denoted as a lambda-term enclosed in curly brackets. For example, the function `pair`, with explicit closures, becomes

    pair := \x y. { \f. f x y , x , y }

meaning that it takes two arguments and produces a closure.  All values are closures, i.e., records with a lambda-term as head term.

Lambda abstractions can take closures as arguments, in which case they must be tagged as such.

    split :: (x -> y -> t) -> x * y -> t
    split := \f {p}. p f

A closure can only be applied to another term. It cannot be unpacked.