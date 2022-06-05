This is just random notes. Chances are that I'll make nothing of them.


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

#Come #$%^&^%$@@!! combino monadi e mutabili?

    Posix.open as Text: IO @FileDescriptor
    Posix.open as Text: @IO FileDescriptor


# Posso assegnare una mutabile ad un'altra?

  @a = enormeBloccoDiDati

  @b = @a


# Posso ritornare solo un attributo?

  f x =
    @a = record x
    @a.attr

