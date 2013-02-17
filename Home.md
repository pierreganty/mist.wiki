<table
  <!-- Must use this literal link syntax to satisfy Safari. (code stolen from contiki wiki)-->
  <tr>
    <td>[Checker](#covchk)</td><td>Coverability Checkers in Mist</td>
  </tr><tr>
    <td>[Input Format](#spec)</td><td>Syntax of the Input Format</td>
  </tr><tr>
    <td>[Useful Links](#ulinks)</td><td>Links of interests</td>
  </tr><tr>
    <td>[Contributors](#contribs)</td><td>Contributors of the project</td>
  </tr>
</table>

<a name="covchk">&nbsp;</a>
Coverability Checkers included in mist
=======

The coverability checkers
implements forward/backward search of the state space using a symbolic data
structure ([[The-Interval-Sharing-Tree-Data-Structure]]). 
The techniques implemented in the various checkers include
abstraction-refinement techniques [GGVanbR09,GVanbR09], efficient traversal
techniques of the state space [DRV01]. The coverability problem is solved on
the Petri net model [DRV01,GGVanbR09,GVanbR09] and on an extension called
Multi-Transfers Net (MTN for short) [DRV02]. Petri nets are useful to model a
wide range of parametric systems (concurrent systems where the number of process
is a priori not known). MTNs allows to model abstractions of multi-threaded
Java programs that forget the identity of the threads using a counting
abstraction but model precisely the synchronization primitive between threads (notify,
notifyall primitives).

There are four different coverability checkers based on various techniques.
* `backward` **(references to cite [GMD+07,DRV02])**: for Petri nets and MTN, backward state space search from the target
states, uses places invariant to prune the search.  In the above context the
algorithm always terminates.  The algorithm also handles the case when the
target set of states is not upward closed or when the guards of the transitions
are not upward closed. However termination is not guaranteed anymore.  A
detailed description of the algorithm is given in [Gan02,Van03].
* `ic4pn` **(reference to cite [GMD+07,GVanbR09])**: for Petri nets only, abstraction refinement algorithm that combines
forward and backward state space traversal.  The abstraction used in there
tries to minimize the dimensionality of the underlying Petri net as described
in [GVanbR09].
* `tsi` **(reference to cite [GMD+07,GGVanbR09])**: for Petri nets only, abstraction refinement algorithm that combines
forward and backward state space traversal.  The abstraction tries to minimize
the number of predicate used for each place in the Petri net as described in
[GGVanbR09].
* `eec` **(references to cite [GMD+07,GRVanb06])**: <font color="red">for Petri nets only</font>, abstraction refinement algorithm that combines
forward state space traversal with predicate enumeration.  The abstraction tries to minimize
the number of predicate used for each place in the Petri net as described in
[GRVanb06]. More details [here](http://www.ulb.ac.be/di/ssd/ggeeraer/eec/).

<font color="red"><b>Warning !</b> Do <b>not</b> run the EEC
implementation of the mist tool on the examples that are not Petri
nets (i.e. Petri nets with transfers or broadcast protocols...), since
the tool <b>will not</b> detect that your source file is not
adequate, <b>will not</b> produce any warning, and <b>will</b> produce
incorrect results !!</font>

## References

[GGVanbR09] Pierre Ganty, Gilles Geeraerts, Jean-Fran&ccedil;ois Raskin and Laurent Van Begin.
_M&eacute;thodes algorithmiques pour l'analyse des r&eacute;seaux de Petri._
Journal of Techniques et Sciences Informatiques 28, 2009.

[GVanbR09] Pierre Ganty, Jean-Fran&ccedil;ois Raskin and Laurent Van Begin.
_From Many Places to Few: Automatic Abstraction Refinement for Petri Nets_.
Invited  extended version. Fundamenta Informaticae 88 (3), 275--305, 2008.

[GMD+07] Pierre Ganty, C&eacute;dric Meuter, Giorgio Delzanno, Gabriel Kalyon, Jean-Fran&ccedil;ois Raskin, Laurent Van Begin. _Symbolic Data Structure for sets of k-uples_.
Technical Report 570, Universit&eacute; Libre de Bruxelles,  2007.

[GRVanb06] 
Gilles Geeraerts and Jean-Fran&ccedil;ois Raskin and Laurent Van Begin. 
_Expand, Enlarge and Check: new algorithms for the coverability problem of WSTS_.
In the Journal of Computer and System Sciences, 72 (1), pages 180--203, 2006.

[Van03] Laurent Van Begin. _Efficient
Verification of Counting Abstractions for Parametric systems_.
Ph.D. Thesis, Universit&eacute; Libre de Bruxelles, Bruxelles, Belgium, 2003.

[DRV02] Giorgio Delzanno, Jean-Fran&ccedil;ois Raskin and Laurent Van
Begin. _Towards the Automated
Verification of Multithreaded Java Programs_. In the proceedings of
the 8th International Conference on Tools and Algorithms for
Construction and Analysis of Systems (TACAS'02), Lecture Notes in
Computer Science 2280, pages 173--187, Springer, 2002.

[DRV01] Giorgio Delzanno, Jean-Fran&ccedil;ois Raskin and Laurent Van
Begin. _Attacking Symbolic State
Explosion_. In the proceedings of&nbsp; the 13th International
Conference on Computer-aided Verification (CAV'01), Lecture Notes in
Computer Science 2102, pages 298--310, Springer, 2001.


<a name="spec">&nbsp;</a> 
# Input format of mist

<pre><font color="#000000"># comments
S ::= <b>vars</b></font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#FF0000">set_of_vars</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000"><b>rules</b></font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#FF0000">set_of_rules</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000"><b>init</b></font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#FF0000">init_states</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000"><b>target</b></font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#FF0000">target_states</font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#000000"><b>invariants</b></font>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<font color="#FF0000">invariant_set</font>
<font color="#FF0000">set_of_vars</font><font color="#000000">::= <i>variable</i> <b>,</b> </font><font color="#FF0000">set_of_vars</font>
<font color="#000000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | <i>variable</i></font>
<font color="#FF0000">set_of_rules</font><font color="#000000">::= </font><font color="#FF0000"> <font color="#FF0000">guard </font><font color="#000000"><b>-></b> </font><font color="#FF0000">effect</font><font color="#000000"><b>;</b> </font> set_of_rules</font>
<font color="#000000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | <i><font color="#3333FF">epsilon</font></i></font>
<font color="#FF0000">guard </font><font color="#000000">::= </font><font color="#FF0000">guard_atom </font><b><font color="#000000">, </font></b><font color="#FF0000">guard</font>
<font color="#FF0000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </font><font color="#000000">| </font><font color="#FF0000">guard_atom</font>
<font color="#FF0000">guard_atom </font><font color="#000000">::= <i>variable</i> <b>>=</b> <i>integer</i></font>
<font color="#000000"><i>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </i>| <i>variable </i><b>=</b><i>integer</i></font>
<font color="#000000"><i>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </i>| <i>variable </i><b>in [</b><i>integer</i><b>, </b><i>integer</i><b>]</b></font>
<font color="#FF0000">effect</font><font color="#000000"> ::= </font><font color="#FF0000">effect_atom <font color="#000000">,</font> effect</font>
<font color="#000000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | </font><font color="#FF0000">effect_atom</font>
<font color="#FF0000">effect_atom </font><font color="#000000">::= <i>variable</i><b>'</b> <b>=</b> </font><font color="#FF0000">assignment_var</font>
<font color="#FF0000">assignment_var </font><font color="#000000">::= <i>variable</i> <b>+</b> </font><font color="#FF0000">assignment_var</font>
<font color="#000000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | <i>integer</i></font>
<font color="#FF0000">init_states </font><font color="#000000">::= </font><font color="#FF0000">guard init_states</font>
<font color="#FF0000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; </font><font color="#000000">| </font><font color="#FF0000">guard</font>
<font color="#FF0000">target_states </font><font color="#000000">::= </font><font color="#FF0000">guard target_states</font>
<font color="#000000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | </font><font color="#FF0000">guard</font>
<font color="#FF0000"></font>
<font color="#FF0000">invariant_set </font><font color="#000000">::= </font><font color="#FF0000">invariant <font color="#000000"><b>EOL</b></font> invariant_set</font>
<font color="#000000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | </font><i><font color="#3333FF">epsilon</font></i>
<font color="#FF0000">invariant <font color="#000000">::=</font> invariant_atom <font color="#000000"><b>,</b></font> invariant</font>
<font color="#000000">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | <font color="#FF0000">invariant_atom</font></font>
<font color="#FF0000">invariant_atom</font><font color="#000000">::=<i>variable</i> <b>=</b> <i>integer</i></font></pre>

## Remarks

* **EOL** means end of line
* in production rule effect_atom, unless specified otherwise, we assume
_x'=x+0_. Also _x+0_ can be abbreviated to _x_
* in production rule effect_atom, the effect that is described must corresponds to a Petri net transition or
to a Petri net extension transition (see the references).
* in production rule assignment_var, + followed by - followed by an integer is abbreviated as - followed by an integer.
e.g. _x' = y+-2_ is abbreviated to _x'=y-2_
* in production rule invariant_atom _x=c_ expresses that, in the equation specifying the invariant, _c_ is the coefficient of
variable _x_.

<a name="ulinks">&nbsp;</a>
# Useful Links

* [CSC](http://www.ulb.ac.be/di/verif/tools.html), besides including a coverability checker, it computes the coverability set. 
* [BFC](http://www.cprover.org/bfc/) coverability checker, developed in Oxford.
* [Petrucchio](http://petruchio.informatik.uni-oldenburg.de/) coverability checker, developped jointly in Oldenburg and Kaiserslautern.

<a name="contribs">&nbsp;</a>
# Contributors

The people behind the Interval Sharing Tree library and Mist are:
* [Pierre Ganty](http://software.imdea.org/people/pierre.ganty/index.html)
* [Laurent Van Begin](http://www.ulb.ac.be/di/ssd/lvbegin/)
* [Giorgio Delzanno](http://www.disi.unige.it/person/DelzannoG/)
* [Jean-Fran&ccedil;ois Raskin](http://www.ulb.ac.be/di/ssd/jfr/)