# **What Did Not Happen**

## **Once possibilities, quantum interference, and the constitution of realized outcomes**

**Warren Jones**  
Collaborative inquiry with CG (ChatGPT)  
December 29, 2026 — working exposition for review

## **Abstract**

Can the availability of a possibility constrain the realization of other possibilities independently of whether it is ever realized?

This question arose in an earlier philosophical investigation of unrealized possibility. We return to it after a separate reconstruction of arithmetic in which magnitude, orientation, cancellation, and mathematical recoverability were examined as distinguishable relationships. Richard Feynman's path-integral formulation prompted the renewed inquiry.

We use conventional mathematical arguments and established quantum-mechanical examples to distinguish the availability of an alternative from its realization, the disappearance of an observable distinction from the loss of the underlying relationship, and the historical standing of an exhausted possibility from the availability of a physical record of it. Interaction-free measurement supplies a particularly instructive example: an actual detection event can disclose conditions under which absorption was possible, even though the detected photon was not absorbed.

These results establish a narrow but consequential conclusion. Relationships among physically available alternatives can constrain measured outcomes without each alternative becoming a separately observed actual event. 

**1\. The question that remained open**

In an earlier essay on *Potential Worlds*, I asked how one might observe that which did not happen. I proposed that unrealized possibilities should not be dismissed merely because they were never actualized.

There were larger hypotheses attached to that inquiry. We set them aside here. The question itself deserves more careful treatment before we return to any proposed cosmology.

We subsequently spent considerable time abstracting familiar arithmetic to distinguish the relationships it articulates. We found that a mathematical result need not retain every distinction among its antecedents, that alternative operations on the same participants can make different determinations distinguishable, and that the unavailability of a relationship in one representation does not necessarily entail its elimination from a larger constitution.

This vocabulary now gives us a more economical way to examine the original question.

We distinguish the following:

| Term | Use in this exposition |
| ----- | ----- |
| **Constitution** | The relationships and conditions governing a specified system and its determinations. |
| **Admissible possibility** | An alternative admitted by the relevant constitution or model. Logical admissibility, nonzero amplitude, and nonzero outcome probability are not automatically equivalent. |
| **Realization** | An outcome obtaining in the specified event or measurement. |
| **Once possibility** | An alternative that was available under earlier conditions but was not realized as the outcome of that event. Its availability at later stages is a further question. |
| **Recoverability** | The ability to distinguish a specified prior relationship using information retained in an accessible constitution. |

A once possibility is not an event that happened in another place merely by virtue of its having been possible. Nor is it an event that could never have happened.

The issue is whether that distinction can have empirical consequences.

## **2\. What zero does not distinguish**

Our Christmas morning investigation began with opposed unity and the relationship through which zero obtains in our proposed arithmetic reconstruction.

Consider the ordinary real-arithmetic pairs

```
(1,-1),\qquad (5,-5),\qquad (100,-100).
```

Combination of the participants gives zero in each case. Contact gives three distinguishable results.

| Participants | Combination (sum) | Contact (product) |
| ----- | ----- | ----- |
| \+1, −1 | 0 | −1 |
| \+5, −5 | 0 | −25 |
| \+100, −100 | 0 | −10,000 |

The numerical result of Combination does not recover the magnitude of the antecedents. Yet if their Contact result p is retained, their common magnitude is recoverable as the square root of −p.

This is not a claim that scalar zero secretly stores the particular pair that produced it. The information is available through a different relationship of the participants.

The point is that **an absence of distinction in a result is not necessarily an absence of distinguishable antecedents**.

We can make this exact. The map C(a,b)=a+b has a whole family of antecedents of zero:

```
\ker C=\{(a,-a):a\in\mathbb R\}.
```

Their shared cancellation does not require their common magnitude to be fixed. The earlier investigation was confined to ordinary arithmetic and did not claim that it made division by zero possible.

This distinction will be useful when we encounter destructive interference.

## **3\. Feynman's alternatives**

In his 1948 formulation of quantum mechanics, Richard Feynman represents the propagation amplitude between specified spacetime endpoints as a formal sum over histories:

```
K(B,A)=\int_{A\to B}e^{iS[x]/\hbar}\,\mathcal D x.
```

Here S\[x\] is the action associated with a candidate history, and ℏ is the reduced Planck constant. The expression is a formulation of quantum dynamics; the integration over histories is not a declaration that each candidate history independently occurs. \[1\]

For real action, the exponential phase factor has the property

```
\left|e^{iS[x]/\hbar}\right|=1.
```

The phase of the factor varies with the history while its magnitude remains one. This is particularly interesting in light of our earlier examination of unit magnitude and distinguishable orientations.

Our mathematical work used \+1, −1, i, and −i as a four-element Contact structure of unit magnitude. The quantum phase factors belong instead to the full unit circle; they are not restricted to those four orientations. The correspondence is the separation of common magnitude from phase, not the identification of quantum mechanics with our reconstruction of numerical unity.

The unit-modulus statement applies to the exponential, not to a complete path contribution with all measure and normalization factors, and certainly not to the probability of each possible history.

What concerns us here is how complex contributions combine.

For two amplitudes A and B associated with indistinguishable alternatives to a measured outcome,

```
|A+B|^2=|A|^2+|B|^2+
2\operatorname{Re}(\overline A B).
```

The final term is a relationship between the contributions. Their individual magnitudes do not determine it.

For example,

```
\left|\frac12+\left(-\frac12\right)\right|^2=0.
```

Neither contribution is zero. The zero probability in this particular amplitude calculation is warranted through their opposition.

The distinction matters: an outcome of zero probability due to interference does not warrant the conclusion that its contributing histories are individually absent from the calculation. More generally, even in ordinary probability theory, a zero-probability event need not be structurally impossible in a continuous sample space. We must not identify admissibility with a single numerical probability without specifying the model.

## **4\. The relationship that changes the outcome**

Consider a balanced Mach–Zehnder interferometer. A single photon enters an apparatus in which two routes contribute coherently to two possible detector outcomes. A phase shifter varies the relative phase φ between the routes.

With suitable conventions for the two beam splitters, the output amplitudes are

```
a_1=\frac{1+e^{i\phi}}2,\qquad
a_2=\frac{1-e^{i\phi}}2.
```

The corresponding probabilities are

```
p_1=\frac{1+\cos\phi}{2},\qquad
p_2=\frac{1-\cos\phi}{2}.
```

These are standard expressions for the ideal interferometer. \[2\]

| Relative phase | Detector 1 | Detector 2 |
| ----- | ----- | ----- |
| 0 | 100% | 0% |
| π/2 | 50% | 50% |
| π | 0% | 100% |

Notice what has changed. The two terms contributing to each output have the same individual magnitude in all three cases. Their relative orientation changes the probability of the outcome.

Repeated single-photon trials disclose this relationship in the detection statistics. It is not necessary to obtain a separate record of which intermediate route the photon traveled in each trial.

This answers the first question of our renewed investigation in an operational sense:

> Can the contribution of an alternative become empirically distinguishable without the alternative itself being independently realized?

The relative contributions of unmarked alternatives are empirically distinguishable without separate observations of their intermediate realization. The experiment alone does not settle whether the photon had a definite path, followed both paths, or should be assigned any classical trajectory at all. Such ontological commitments are not required for the result.

## **5\. Distinction can constrain distinction**

Suppose we now make the two routes identifiable by correlating them with physical markers. For example, each route could produce a different polarization state.

This is not merely naming the alternatives A and B. It constitutes a physical relationship between path and marker.

In 1996, Berthold-Georg Englert established a bound relating the availability of which-way information D to the visibility V of interference:

```
D^2+V^2\leq 1.
```

The relationship has been investigated experimentally, including in atom interferometry. \[3,4\]

Perfect distinguishability of the routes excludes the ordinary interference fringes. Conversely, perfect fringe visibility precludes which-way information in this model. Partial distinguishability allows intermediate visibility; the inequality does not imply that all situations attain equality.

This appears initially to stand against one of our methodological commitments: *whatever obtains, remains*. Has making the paths independently distinguishable eliminated the relationship between their contributions?

Not necessarily.

Let the marker states H and V be orthogonal. Consider these two coherent joint states:

```
|\Psi_+\rangle=
\frac{|A,H\rangle+|B,V\rangle}{\sqrt2},
\qquad
|\Psi_-\rangle=
\frac{|A,H\rangle-|B,V\rangle}{\sqrt2}.
```

The notation describes the joint path and marker constitution. The opposed signs distinguish their relative phase.

If we inspect either the path subsystem or the marker subsystem alone, the two states give identical reduced quantum states. In each case, the two local alternatives are equally weighted and the local coherence is absent. Yet the joint states are orthogonal:

```
\langle\Psi_+|\Psi_-\rangle=0.
```

A suitable joint measurement distinguishes them.

| Constitution examined | Can the two states be distinguished? |
| ----- | ----- |
| Path alone | No |
| Marker alone | No |
| Joint path–marker system | Yes |

The quantum eraser illustrates how this matters operationally. Measuring the marker in a basis which does not reveal the original path, and sorting the detection events according to that measurement, reveals complementary interference patterns. This does not alter the unsorted detection record or reverse an earlier event. It reveals correlations retained in the coherent joint system. \[5\]

Thus, a further distinction can constrain the accessibility of another distinction without eliminating it from the larger constitution.

## **6\. What remains — and in what sense?**

We must distinguish at least three respects in which a relationship might remain.

* **Structural retention:** The relationship is still encoded in a larger mathematical or physical constitution.  
* **Recoverable retention:** Available operations or observations suffice to distinguish that relationship.  
* **Historical retention:** It obtained, or was available, under specified earlier conditions, whether or not evidence of it remains accessible.

These do not imply one another without additional conditions. A preserved relationship may be inaccessible to us. A historically true proposition need not imply that the contemporary physical system stores a recoverable record of it.

Our earlier work on recoverability provides an exact criterion. Suppose R(h) is a property of an antecedent h, and L(h) is the information retained by an accessible representation. Then R is recoverable as a function of L precisely when indistinguishable L-results always agree in the property R:

```
L(h_1)=L(h_2)\quad\Longrightarrow\quad R(h_1)=R(h_2).
```

If the condition holds, assign to each value of L the common value of R associated with it. This defines a recovery function. If it fails, the retained information does not warrant a unique recovery.

This is an elementary mathematical criterion, not a guarantee that the recovery can be efficiently computed or physically implemented. In particular, arbitrary distinct quantum states are not necessarily perfectly distinguishable by a single measurement. The orthogonal joint states in the preceding section are a case where the appropriate distinguishing measurement exists.

This also clarifies the author's qualification of what remains: it may remain only as a once possibility.

## **7\. Once possibilities**

Suppose three mutually exclusive alternatives are available at a particular stage:

```
\Omega=\{A,B,C\}.
```

If A is realized, B and C remain distinguishable as alternatives that were once available but were not realized in that event.

What changes is the relationship of those alternatives to the realized outcome. What does not change is the fact that they were available under the earlier conditions.

| Proposition about B | Status |
| ----- | ----- |
| B was available initially | True, by the specified constitution |
| B was the actual outcome | False |
| B remains available as an alternative to the completed event | False |
| An event of the same kind as B can occur later | Depends on subsequent conditions |

We have not made B a realized historical event. What obtained was its possibility.

We should also not assume that the actuality of A by itself discloses all of its unrealized alternatives. Consider two possible prior constitutions:

```
\Omega_0=\{A\},\qquad \Omega_1=\{A,B,C\}.
```

An observation of A is compatible with both constitutions. It does not suffice to establish that B was once possible. An observation of C, on the other hand, excludes the first constitution in this specified pair of models. It provides a reason, conditional on the model class, to infer the availability of B.

A realized outcome can therefore distinguish a prior possibility if the outcome, together with retained conditions, sufficiently distinguishes the constitution that admitted it.

Can we find a physical example?

## **8\. Observing the possibility of an event that did not happen**

In 1993, Avshalom Elitzur and Lev Vaidman proposed quantum-mechanical interaction-free measurements. The proposal was followed by experimental demonstrations. \[6,7\]

Return to the balanced interferometer of Section 4, adjusted so that with both routes open, Detector 1 receives every photon and Detector 2 remains dark.

Now introduce a perfectly absorbing object in one arm.

In the ideal model, the photon incident on the object is absorbed. The amplitude from the unobstructed arm can still reach either detector. The coherent cancellation that previously prevented detection at Detector 2 no longer obtains.

The ideal probabilities are:

| Outcome | Both routes open | Absorbing object present |
| ----- | ----- | ----- |
| Detection at D1 | 1 | 1/4 |
| Detection at D2 | 0 | 1/4 |
| Absorption | 0 | 1/2 |

These probabilities follow directly from the balanced beam splitters. When the object is present, half the probability goes to absorption. The remaining half is divided equally between the two output ports.

The instructive outcome is detection at D2.

Under the stated conditions, D2 cannot register a photon if both routes are open. Its registration therefore establishes which of the two controlled configurations was present. Yet the registered photon was not absorbed.

In that successful trial we can establish:

* An absorbing object was present.  
* Absorption was a possible outcome of the measurement.  
* Absorption was not the realized outcome.  
* A detector event made distinguishable the earlier conditions under which absorption was possible.

This is the precise sense in which the realization of an outcome can disclose the constitution of an alternative that was never realized in that trial.

It is essential to state the controlled conditions. An ordinary laboratory instrument can have imperfections, stray phase shifts, and detector noise. A dark-port detection would not establish the presence of an absorber if other unexcluded configurations could also produce it. The inference depends on the specified apparatus, model class, and accuracy of the measurements.

Nor does the result require the assertion that an abstract possibility acts as an independent physical force. The absorbing object and the quantum dynamics constitute the alternatives and their different contributions. The experiment shows that the availability of an absorption outcome, as part of this physical constitution, is relevant to the observed distribution even in successful trials where absorption never occurs.

## **9\. The question answered**

We can now return to the question with which we began:

> Can the availability of a possibility constrain the realization of other possibilities independently of whether it is ever realized?

**Yes, in a specified constitution whose dynamics relate the alternatives.**

Interference shows that the relationship of alternatives can constrain the probability of an outcome, even to zero. Interaction-free measurement shows that admitting a physically possible absorption outcome can make a previously dark detector available, while a successful detection also establishes that absorption did not occur in that trial.

In both examples, the relevant physical relationships are part of the constitution prior to observation. Their consequences are not conditional upon each contributing alternative becoming a separately observed actual event.

The qualification is necessary: an abstract list of possibilities does not uniquely determine a dynamics or a probability distribution. Two models can admit the same outcome set while assigning different probabilities. Merely naming an alternative provides no warrant for attributing a physical consequence to it.

We are not proposing that everything imaginable influences every realized event. We are establishing that **nonrealization is not equivalent to irrelevance within a constitution whose relationships include the alternatives**.

This is both a more modest and a more precise answer to the inquiry that I began in *Potential Worlds*.

## **Conclusion**

Our mathematical work began with the distinction between magnitude and Valence, followed it through cancellation and recoverability, and gave us reasons not to equate an absence of distinguishability with an absence of antecedent relationships.

These distinctions find a useful application in established quantum mechanics:

* Nonzero contributions can cancel.  
* Relationships among contributions can determine measurable outcome probabilities.  
* Independent path distinguishability can suppress ordinary interference.  
* A coherent larger system can retain a relationship that its subsystems do not separately reveal.  
* An actual outcome, under specified conditions, can disclose a once possibility that was never realized in that event.

The earlier hypotheses about dark matter, dark energy, and the origin of gravitational behavior are not settled by this work. Neither is the ontology of quantum histories. We need not decide those questions in order to retain the present findings.

For any given realized event, there can be a difference between what occurred and what helped determine the conditions under which it could occur.

What did not happen need not have been impossible. What was possible need not have become actual. And the relationships governing what was possible need not have been irrelevant to what did become actual.

**The realization of an outcome can be constrained by relationships among alternatives, without requiring the independent realization of every alternative.**

*Whatever obtains, remains — in the respect in which it obtained.*

---

## **References and antecedent writings**

The physics examples use existing theory and experiments. They are mathematical and empirical instruments for the philosophical inquiry, not claims of newly discovered quantum-mechanical effects.

1. R. P. Feynman, [Space-Time Approach to Non-Relativistic Quantum Mechanics](https://doi.org/10.1103/RevModPhys.20.367), *Reviews of Modern Physics* 20, 367 (1948). [Open Caltech record](https://authors.library.caltech.edu/records/9h858-5hv71).  
2. [Interactive tutorial to improve student understanding of single photon experiments involving a Mach–Zehnder interferometer](https://doi.org/10.1088/0143-0807/37/2/024001), *European Journal of Physics* 37 (2016).  
3. B.-G. Englert, [Fringe Visibility and Which-Way Information: An Inequality](https://doi.org/10.1103/PhysRevLett.77.2154), *Physical Review Letters* 77, 2154 (1996).  
4. [Fringe Visibility and Which-Way Information in an Atom Interferometer](https://doi.org/10.1103/PhysRevLett.81.5705), *Physical Review Letters* 81, 5705 (1998).  
5. F. Rioux, [Which Path Information and the Quantum Eraser](https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Quantum_Tutorials_%28Rioux%29/01%3A_Quantum_Fundamentals/1.44%3A_Which_Path_Information_and_the_Quantum_Eraser), instructional exposition.  
6. A. C. Elitzur and L. Vaidman, [Quantum Mechanical Interaction-Free Measurements](https://arxiv.org/abs/hep-th/9305002) (1993).  
7. P. G. Kwiat et al., [Interaction-Free Measurement](https://doi.org/10.1103/PhysRevLett.74.4763), *Physical Review Letters* 74, 4763 (1995).

Antecedent writings by Warren Jones, with CG in the collaborative mathematical work:

* *Potential Worlds* (earlier philosophical inquiry).  
* *The Tao of Math* (November 24, 2026).  
* *What Expansion Does Not Change* (December 19, 2026).  
* *Inhabiting Possibility* (December 21, 2026).  
* *What Has Already Obtained* (December 23, 2026).  
* *What Zero Does Not Distinguish* (December 25, 2026).

The companion *Possibility and Recoverability* working ledger records the sequence of questions, conditional arguments, sources, and limits. This exposition is a working review draft rather than a complete specialist audit of the physics literature.

