THESE ARE PERSONAL NOTES

Chances are that it's a bad idea and I'll make nothing of them.




`@` diventa parte del nome di una variabile
@ diventa parte del tipo

`SPCore.toMutable as a: @a` is required to explicitly translate an immutable into a mutable.
Non c'e' nessuna conversione automatica da mutabili a immutabili.

Le mutabili non possono contenere funzioni in modo esplicito (ma possono contenere tyvar che accettano funzioni).
Blocchi che dichiarano mutabili non possono ritornare funzioni.

Tutte le mutabili dichiarate in un blocco e non ritornate da quel blocco vengono automaticamente distrutte alla fine del blocco.

Se una chiamata ritorna una mutabile e la mutabile non e' usata, viene automaticamente distrutta.


    Number.fromMutable as @Number n: Number n
    Number.set as @Number n: Number n: None

    Text.fromMutable as @s: s

    Array.fromList as [item]: @Array item
    Array.init as Int: (Int: item): @Array item
    Array.get as Int: @Array item: Maybe item


Una funzione puo' "consumare" il suo argomento se dichiarata in modo particolare (per adesso sto usando la parola chiave **eat**).
Una volta consumata da una funzione, la mutabile non puo' essere piu' utilizzata all'interno del blocco.

Una funzione dichiarate con *eat* **deve** consumare il suo argomento.


Problemi
========

# Come #$%^&^%$@@!! combino monadi e mutabili?

    Posix.open as Text: IO @FileDescriptor
    Posix.open as Text: @IO FileDescriptor


    # in pratica:
    Posix.open "blah.txt"
    >> Posix.onOk @descriptor:

    # here `@descriptor` can be used without constraints
    # can I do anything bad?
 
    # can I `return` it?
    IO.succeed @descriptor

    # When is `@descriptor` closed?

 Posso avere `Result Text @Int`?

 Posso avere un `Array @ConnectedSocket`?



Problemi risolti
================

# Posso ritornare solo un attributo?
  (Rust come gestisce questo caso?)

    f x =
      @a = record x
      @a.attr

  ----> No. =|



# Can a function return its mutable argument?
  ---> Yes if it consumes its argument

    f @x as eat @a: @a =
        @x


# Posso assegnare una mutabile ad un'altra?

  ---> Yes but only with an explicit helper function:
    @b = Number.clone @a


# Posso ritornare una mutabile trasformandola in immutabile?

  ---> Si, consumando la mutabile

    Number.consume as *eat* @Number n: Number n

    f x as Int: Int
      @m = SPCore.toMutable x
      Number.consume @m
