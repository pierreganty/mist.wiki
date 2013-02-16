<!-- MATH
 $x \in [a,b]$
 -->
<div style="text-align: justify;">The IST library is a C library that
provides a set of functions together with the IST data structure to
manipulate interval constraints (i.e. contraints of the form 
 <pre>a <= x <= b</pre> where `a` is a natural number and `b` is a natural number of +infinity

in a multi-dimensional space.&nbsp;  More precisely, the sets that can
be represented by IST are the sets that can be defined by formulas
constructed from the following grammar

    phi := x in [a,b] | phi /\ phi | not(phi)

where boolean connectors have the usual semantics.
IST is an extension of the CST _Covering
Sharing Trees_) [DR00,DRV04] data structure based on the _Sharing Tree_ data structure [Zam97]. CST
allows to represent the sets that can be defined by formulas constructed
from the following grammar

     phi := x in [a,+infty] | phi /\ phi | phi \/ phi

Additionally to the traditional operations on sets [GMD+07,Gan02], some useful
operations for the verification of discrete systems have been implemented
[Van03, Gan02, DRV02]. An example of discrete systems which are handled by the
library are models obtained by applying a so-called counting abstraction on
abstractions of multi-threaded Java programs. The verification problem that is
solved using the library is the coverability problem (a mild form of the
reachability problem). We developed some coverability checking tools. More
information is given in the section about coverability checkers.


## References

[GMD+07] Pierre Ganty, C&eacute;dric Meuter, Giorgio Delzanno, Gabriel Kalyon, Jean-Fran&ccedil;ois Raskin, Laurent Van Begin. _Symbolic Data Structure for sets of k-uples_.
Technical Report 570, Universit&eacute; Libre de Bruxelles,  2007.


[GVanb04] Pierre Ganty, Laurent Van Begin.
_Non Deterministic Automata for the Efficient Representation of Infinite-state Systems_.
Proceedings of CP+CV, 1st workshop on Constraint Programming and Constraints for Verification, Barcelona, Spain, 2004.

[DRV04] Giorgio Delzanno, Jean-Fran&ccedil;ois Raskin and Laurent Van
Begin. _CSTs (Covering Sharing
Trees):&nbsp; compact Data Structures for Parameterized Verification._
Will appear in Software Tools for Technology Transfer manuscript, 2004.

[Gan02] Pierre Ganty. _Algorithmes et
structures de donn&eacute;es efficaces pour la manipulation de
contraintes sur les intervalles._ Master's Thesis,
Universit&eacute; Libre de Bruxelles, Bruxelles, Belgium, 2002.

[DR00] Giorgio Delzanno and Jean-Fran&ccedil;ois Raskin. _Symbolic Representation of Upward-Closed
Sets_. In the proceedings of the 6th International Conference on
Tools and Algorithms for Construction and Analysis of Systems
(TACAS'00), Lecture Notes in Computer Science 1785, pages 426--440,
Springer, 2000.

[Zam97] Denis Zampuni&eacute;ris. _The
Sharing Tree data structure: Theory and Applications in Formal
Verification_. Ph.D. Thesis, Facult&eacute;s Universitaires
Notre-Dame de la Paix, Namur, Belgium.