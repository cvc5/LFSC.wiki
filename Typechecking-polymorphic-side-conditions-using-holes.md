# The problem

While LFSC does support dependent typing, it currently requires that all side condition programs have simple (non-dependent) type and all match forms discriminate on data whose head has simple type.

The reason for this is that dependent typing in the context of flow control is hard. The main language is free of flow control, so we restrict dependent typing to the main language.

This means that programs cannot be written such as the one at the end of this code snippet

```lisp
; sorts
(declare sort type)                          ; sort
(declare arrow (! s1 sort (! s2 sort sort))) ; function sort

; terms
(declare term (! t sort type))
(declare apply (! s1 sort
               (! s2 sort
               (! t1 (term (arrow s1 s2))
               (! t2 (term s1)
                (term s2))))))

; A dependently-typed function for counting the number of applications in a
; term.
(program count_apps ((s sort) (t (term s))) mpz
  ; Implementation ...
  )
```

Note that since the type of the second argument depends on the value of the first, this program has dependent type and is not acceptable.

# A solution

Let's imagine what an implementation of the above program would look like:

```lisp
(program count_apps ((s sort) (t (term s))) mpz
  (match t
    ((apply s1 s' f a) ; ??? Unification? Equality?
      (mp_add 1
        (mp_add (count_apps s1 a)
                (count_apps (arrow s1 s) f))))
    (default 0)))
```

The interesting bit here is the `s'` binding in the `apply` case. The type of apply guarantees that the value `s'` here must be equal to the value `s`. This in turn means that `f`'s type (`(arrow s1 s')`) is equal to `(arrow s1 s)`, as claimed. While this example, could be written differently, its current form is well-type, and illustrates the kind of challenges that arise when you mix control flow with dependent types: typing constraints and program properties (value equality) start to mix.

Our fix is a simple restriction: the type-checker will only reason about equalities involving *anonymous terms*, which are not usable in the program by virtue of their anonymity. More concretely, we allow for holes in side-condition match bindings, accepting the following version of the above program:

```lisp
(program count_apps ((s sort) (t (term s))) mpz
  (match t
    ((apply s1 _ f a)
      (mp_add 1
        (mp_add (count_apps s1 a)
                (count_apps (arrow s1 s) f))))
    (default 0)))
```

The idea here is that by using a `_` in place of a binder, we allow LFSC to set a value for `_` in order to type the program. Essentially, `_` is a name for an anonymous term whose value can be chosen in order to make the rest of the program type check. Even though the underscore represents a term, it effectively plays the role of an *inferable* type variable, since its anonymity prevents it from being used in the program itself.

# Errors

There are lots of things that cannot be expressed in this system. In general, if the well-typedness of some program depends on an equality of named variables, (e.g. `s' == s` in the example above), then the program will not type-check. It's easy enough to turn this into an error saying something like "a type depending on `s'` must be equal to a type depending on `s`, which cannot be true for general `s` and `s'`".

# Implementation

Alex Ozdemir (me) has implemented the above type-checking algorithm in his own LFSC implementation. We haven't implemented it in main LFSC because we don't have a need for it right now.

# Runtime extension

You could imagine circumventing some of the above restrictions using a casting primitive. It's unclear how that would work given that types are gone at runtime.

