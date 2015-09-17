#Peer review For group: Erland, Jönsson (ej222ru)

The first thing that struck us was that the domain model seemed a little too simple. Simple is
good but we think this level of simpleness leave too much vital information out. For example.
A person can something
authentication.
What is the association/relation between person
and authentication? Why should a person do the authentication?

The second thing that strikes us is the total lack of attributes. We would suggest chapter
9.12 in the book Applying UML And Patterns by Craig Larman where you can find good
advice about attributes. When you start to apply attributes you probably also find that some
more conceptual classes might be needed. After all, as Larman states on page 133:
“Identifying a rich set of conceptual classes is at the heart of OO analysis”.

A way to identify more conceptual classes from the use cases is described pretty good in the
book. “Another useful technique [...] : Identify the nouns and noun phrases in textual
descriptions of a domain, and consider them as candidate conceptual classes or attributes”
(Larman p. 141).

We also think this model could have some wrong statements. According to the model, any
person can assign berth. According to the use cases only the secretary can do that. More
detail is needed in order to communicate all the needs for the system. With some additional
classes, as suggested above, this problem will probably disappear.

Sources:
Applying UML And Patterns (third edition) by Craig Larman, 2005. ISBN 0131489062