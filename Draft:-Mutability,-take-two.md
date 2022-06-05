THESE NOTES ARE NOT MEANT FOR PUBLIC CONSUMPTION

Chances are that I'll make nothing of them.


----> IMPORTANTE: devo testare in pratica come questo sistema funzionerebbe per il Lexer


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


A differenza dei tipi lineari, non c'e' un modo per "consumare" una mutabile.



Problemi
========

# Can a function return its mutable argument?

    f @x as @a: @a =
        @x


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


# Posso assegnare una mutabile ad un'altra?

    @a = enormeBloccoDiDati

    @b = @a

  Serve una chiamata esplicita anche per numeri?

    @b = Number.clone @a


# Posso ritornare solo un attributo?
  (Rust come gestisce questo caso?)

    f x =
      @a = record x
      @a.attr

# Posso ritornare una mutabile trasformandola in immutabile?

    Number.consume as @Number n: Number n

    f x as Int: Int
      @m = SPCore.toMutable x
      Number.consume @m

  --> Questo la "comsuma", ie devo garantire che dopo la chiamata @m non puo' piu' essere usata!
  --> Finisco per implementare esattamente il borrow checker di Rust -_-