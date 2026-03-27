# Knowiedge Representation and Reasoning

## DEFAULTS

In Chapter 8 on frames, the kind of reasoning we saw exemplified by the inheritance of properties was actually a simple form of default reasoning , where a slot was assumed to have a certain value unless a different one was provided explicitly. In Chapter 10 on inheritance, we also considered a form of default reasoning in hierarchies. We might know, for example, that elephants are gray, but understand that there could be special kinds of elephants that are not. In this chapter, we look at this form of default reasoning in detail and in logical terms, without tying our analysis either to procedural considerations or to the topology of a network as we did earlier.

## 11.1 INTRODUCTION

Despite the fact that FOL is an extremely expressive representation language, it is nonetheless restricted in the patterns of reasoning it admits. To see this, imagine that we have a KB in FOL that contains facts about animals of various sorts, and that we would like to find out whether a particular individual, Fido, is a carnivore. Assuming that the KB contains the sentence Dog ( fido ), there are only two possibilities for getting to the conclusion Carnivore ( fido ):

1. the KB contains other facts that mention the constant fido explicitly;
2. the KB entails a universal of the form ∀ x . Dog ( x ) ⊃ Carnivore ( x ).

It is not too hard to see that if neither of these two conditions are satisfied, the desired conclusion simply cannot be derived: There is a logical interpretation that satisfies the KB but not Carnivore ( fido ). 1 So it is clear that if we want to deduce something about a particular dog that we know nothing else about, the only option available to us in FOL is to use what we know about each and every dog. In general, to reason from P ( a ) to Q ( a ) in FOL where we know nothing else about a itself, we need to use what is known to hold for all instances of P .

## 11.1.1 Generics and Universals

So what is the problem? All along, we have been imagining that we will build a KB that contains facts about a wide variety of topics, somewhat like an encyclopedia. There would be 'entries' on turtles, violins, wildflowers, and ferris wheels as in normal encyclopedias, as well as entries on more mundane subjects, like grocery stores, birthday parties, rubber balls, and haircuts. Clearly, what we would like to say about these topics goes beyond facts about particular cases of turtles or violins. The troublesome fact of the matter is that although we may have a great deal to write down about violins, say, almost none of it applies to all violins. The problem is how to express what we know about the topics in general using FOL, and in particular using universal quantification.

We might want to state, for example,

Violins have four strings to distinguish them from guitars, which have six. But we most assuredly do not want to state,

All violins have four strings because, obviously, this would rule out a violin with a string added or removed. One possible solution is to attempt to enumerate the conditions under which violins would not have four strings:

All violins that are not P 1 or P 2 or . . . or Pn have four strings where the Pi state the various exceptional cases. The challenge is to characterize these cases. We would need to cover at least the following: natural manufacturing (or genetic) varieties, like electric violins; cases in exceptional circumstances, like violins that have been modified or damaged; borderline cases, like miniature toy violins; imagined cases, like

1 The construction is as follows: Take any model /Ifractur = 〈 D , I 〉 of the KB that satisfies the first, but not the second, of the two conditions. So there is a dog d in D that is not a carnivore. Let /Ifractur ′ = 〈 D , I ′ 〉 be just like /Ifractur except that I ′ [ fido ] = d . Because KB contains no facts other than Dog ( fido ) that mention fido , /Ifractur ′ still satisfies KB, but /Ifractur ′ satisfies ¬ Carnivore ( fido ).

multiplayer violins (whatever they might be); and so on. Because of the range of possibilities, we are almost reduced to saying,

All violins have four strings except those that do not a true but vacuous universal.

This is obviously not just a problem with the topic of violins. When we say that lemons are yellow and tart, that polar bears are white and live in Arctic regions, that birds have wings and fly, that children sing 'Happy Birthday' at birthday parties, that banks are closed on Sundays, and on and on, we do not mean to say that such sentences hold of each and every instance of the corresponding class. Yet the facts are true; it would be wrong to say that at birthday parties children sing 'Oh! Susanna,' for example.

So we need to distinguish between universals , properties that do hold for all instances, easily expressible in FOL, and generics , properties that hold 'in general.' Much of our commonsense knowledge of the world appears to be concerned with generics, so it is quite important to consider formalisms that go beyond FOL in allowing us to handle general, but not truly universal, knowledge.

## 11.1.2 Default Reasoning

Assuming we know that dogs are, generally speaking, carnivores, and that Fido is a dog, under what circumstances is it appropriate to infer that Fido is a carnivore? The answer we will consider in very general terms is this:

Giventhata P is generally a Q , and given that P ( a ) is true, it is reasonable to conclude that Q ( a ) is true unless there is a good reason not to.

This answer is unfortunately somewhat vague: Exactly what constitutes a good reason not to conclude something? Different ways of making this precise will be the subject of the rest of the chapter. 2

One thing to notice, however, is that if absolutely nothing is known about the individual a except that it is an instance of P , then we ought to be able to conclude that it is an instance of Q , because there can be nothing that would urge us not to. When we happen to know that a polar bear has been rolling in the mud, or swimming in an algaeridden pool, or playing with paint cans, then we may not be willing to conclude anything about its color; but if all we know is that the individual is a polar bear, it seems perfectly reasonable to conclude that it is white.

2 In Chapter 12 we consider ways of dealing with this issue numerically. Here our approach is qualitative.

Note, however, that just because we don't know that the bear has been blackened by soot, for example, doesn't mean that it hasn't been. The conclusion does not have the guarantee of logical soundness; everything else we believe about polar bears could be true without this particular bear being white. It is only a reasonable default . That is to say, if we are pressed for some reason to come to some decision about its color, white is a reasonable choice. We would be prepared to retract that belief if appropriate evidence were encountered later. In general, this form of reasoning, which involves applying some general though not universal fact to a particular individual, is called default reasoning .

We do not want to suggest, however, that the only source of default reasoning has to do with general properties of kinds like violins, polar bears, or birthday parties. There are a wide variety of reasons for wanting to conclude Q ( a ) given P ( a ) even in the absence of true universal quantification. Here are some examples:

## General Statements

- ■ normal : Under typical circumstances, P s are Q s. (People work close to where they live. Children enjoy singing.)
- ■ prototypical : The prototypical P is a Q . (Apples are red. Owls hunt at night.)
- ■ statistical : Most P s are Q s. (The people in the waiting room are growing impatient.)

## Lack of Information to the Contrary

- ■ familiarity : If a P was not a Q , you would know it. (No nation has a political leader more than 7 feet tall.)
- ■ group confidence : All the known P s are known (or assumed) to be Q s. (Natural languages are easy for children to learn.)

## Conventional Uses

- ■ conversational : A P is a Q , unless I tell you otherwise. (Being told 'The closest gas station is two blocks east,' the assumed default is that the gas station is open.)
- ■ representational : A P is a Q , unless otherwise indicated. (The speed limit in a city. An open door to an office, meaning that the occupant can be disturbed.)

## Persistence

- ■ inertia : A P is a Q unless something changes it. (Marital status. The position of objects [within limits].)

- ■ time : A P is a Q if it used to be a Q . (The color of objects. Their sizes.)

This list is not intended to be exhaustive. But it does suggest the very wide variety of sources of default information. In all cases, our concern in this chapter will be the same: how to characterize precisely when, in the absence of universals, it is appropriate to draw a default conclusion. In so doing, we will only use the simplest of examples, like the default that birds fly, which in FOL would have to be approximated by ∀ x ( Bird ( x ) ⊃ Flies ( x )). But the techniques considered here apply to all the various forms of defaults, which, as we have argued, cover much of what we know.

## 11.1.3 Nonmonotonicity

In the rest of this chapter, we will consider four approaches to default reasoning: closed-world reasoning, circumscription, default logic, and autoepistemic logic. In all cases, we start with a KB from which we wish to derive a set of implicit beliefs. In the simple case with no default reasoning, implicit beliefs are just the entailments of the KB; with defaults, we go beyond these by making various assumptions.

Ordinary deductive reasoning is monotonic , which is to say that new facts can only produce additional beliefs. In other words, if KB1 | = α , then KB2 | = α , for any KB2 such that KB1 ⊆ KB2. However, default reasoning is nonmonotonic : New facts will sometimes invalidate previous beliefs. For example, if we are only told that Tweety is a bird, we may believe that Tweety flies. However, if we are now told that Tweety is an emu, we may no longer believe that she flies. This is because the belief that Tweety flies was a default based on an absence of information to the contrary. When we find out that Tweety is an exceptional bird, we reconsider.

For this reason, default reasoning of the kind we will discuss in this chapter is often called nonmonotonic reasoning , where the emphasis is not so much on how assumptions are made or where they come from, but on inference relations that are similar to entailment, but which are nonmonotonic.

## 11.2 CLOSED-WORLD REASONING

The simplest formalization of default reasoning we will consider was also the first to be developed, and is based on the following observation:

Imagine representing facts about the world in FOL with some natural vocabulary of predicate, function, and constant symbols. Of the large (but finite) number of atomic sentences that can be formed, only a very

small fraction are expected to be true . A reasonable representational convention, then, is to explicitly represent the true atomic sentences, and to assume that any unmentioned atomic sentence is false.

Consider, for example, information sources like an airline flight guide. The kind of information we find in a such a guide might be roughly represented in FOL by sentences like

DirectConnect(cleveland,toronto), DirectConnect(toronto,northBay),

DirectConnect(cleveland,phoenix), telling us which cities have flights between them. What we do not expect to find in such a guide are statements about which cities do not have flights between them:

¬ DirectConnect(northBay,phoenix).

The convention is that if an airline guide does not list a flight between two cities, then there is none. Similar conventions are used, of course, in encyclopedias, dictionaries, maps, and many other information sources. It is also the assumption used in computerized databases, modeled exactly on such information sources. 3

## 11.2.1 The Closed-World Assumption

In general terms, the assumption here, called the closed-world assumption (CWA), is the following:

Unless an atomic sentence is known to be true, it can be assumed to be false.

Note that expressed this way, the CWA can be seen to involve a form of default reasoning. A sentence assumed to be false could later be determined in fact to be true.

Perhaps the easiest way to formalize the reasoning inherent in the CWA is to consider a new form of entailment, | = C , where we say that KB | = C α if and only if KB + | = α , where

So | = C is just like ordinary entailment, except with respect to an augmented KB, namely one that includes all negative atomic facts not

KB + = KB ∪ {¬ p | p is atomic and KB /negationslash| = p } .

3 Note that it is clearly possible to represent knowledge in a dual vocabulary where most of the atomic sentences would be true and where the opposite convention would be more appropriate. In everyday information sources, we tend not to do this.

explicitly ruled out by the KB. 4 In the airline guide example, KB + would include all the appropriate ¬ DirectConnect ( c 1, c 2) sentences.

## 11.2.2 Consistency and Completeness of Knowledge

It is useful to introduce two terms at this point: We say that a KB exhibits consistent knowledge if and only if there is no sentence α such that both α and ¬ α are known. This is the same as requiring the KB to be satisfiable. We also say that a KB exhibits complete knowledge if and only if for every sentence α (within its vocabulary), either α or ¬ α is known.

In general, of course, knowledge can be incomplete. For example, suppose KB consists of a single sentence, ( p ∨ q ). Then, KB does not entail either p or ¬ p , and so exhibits incomplete knowledge. If we consider the CWA as we have formalized it, however, for any sentence α , it holds that either KB | = C α or KB | = C ¬ α . (The argument is by induction on the length of α .) So with the CWA we have completely filled out the entailment relation for the KB. Every sentence is decided by KB + , that is, either it or its negation is entailed by KB + .

It is not hard to see that if a KB is complete in this sense (the way KB + is), it also has the property that if it tells us that one of two sentences is true, then it must also tell us which. In other words, if KB exhibits complete knowledge and KB | = ( α ∨ β ), then KB | = α or KB | = β . Again, note that this is not the case in general, for example, for the KB comprising only ( p ∨ q ), as described a moment ago.

The idea behind the CWA then, is to act as if the KB represented complete knowledge. Whenever KB /negationslash| = p , then either KB | = ¬ p directly, or the assumption is that ¬ p is what was intended and it is conceptually added to the KB.

## 11.2.3 Query Evaluation

The fact that every sentence is decided by the CWA allows queries to be handled in a very direct way. The question as to whether KB | = C α ends up reducing to a collection of questions about the literals in α . We begin with the following general properties of entailment:

1. KB | = ( α ∧ β ) iff KB | = α and KB | = β .
2. KB | = ¬¬ α iff KB | = α .
3. KB | = ¬ ( α ∨ β ) iff KB | = ¬ α and KB | = ¬ β .

4 This definition applies to the propositional subset of FOL. We will deal with quantifiers later.

Next, because KB + is complete, we also have the following properties:

4. KB | = C ( α ∨ β ) iff KB | = C α or KB | = C β .
5. KB | = C ¬ ( α ∧ β ) iff KB | = C ¬ α or KB | = C ¬ β .

Putting all of these together, we can recursively reduce any question about whether KB | = C α to a set of questions about the literals in α . For example, it is the case that

```
KB | = C (( p ∧ q ) ∨¬ ( r ∧¬ s )) iff either both KB | = C p and KB | = C q , or KB | = C ¬ r , or KB | = C s .
```

If we further assume that KB + is consistent (which we discuss later), we get the following:

6. If KB + is consistent, KB | = C ¬ α iff KB /negationslash| = C α .

With this extra condition, we can reduce a query to a set of questions about the atoms in α . For example, assuming consistency, the sentence (( p ∧ q ) ∨ ¬ ( r ∧ ¬ s )) will be entailed under the CWA if and only if either both p and q are entailed or r is not entailed or s is entailed. What this suggests is that for a KB that is consistent and complete, entailment conditions are just like truth conditions: A conjunction is entailed if and only if both conjuncts are, a disjunction is entailed if and only if either disjunct is, and a negation is entailed if and only if the negated sentence is not entailed. As long as we have a way of handling atomic queries, all other queries can be handled recursively. 5

## 11.2.4 Consistency and a Generalized Assumption

Just because a KB is consistent does not mean that KB + will also be consistent. Consider, for example, the consistent KB composed of the single sentence ( p ∨ q ), mentioned earlier. Because KB /negationslash| = p , it is the case that ¬ p ∈ KB + . Similarly, ¬ q ∈ KB + . So KB + contains { ( p ∨ q ), ¬ p , ¬ q } , and thus is inconsistent. In this case, KB | = C α , for every sentence α .

On the other hand, it is clear that if a KB consists of just atomic sentences (like the DirectConnect KB, which was discussed earlier) and is itself consistent, then KB + will be consistent. The same is true if the KB contains conjunctions of atomic sentences (or of other conjunctions). It is also true if the KB contains disjunctions of negative literals.

5 We will explore the implications of this for reasoning procedures in Chapter 16.

But it is not clear what a reasonable closure assumption should be for disjunctions like ( p ∨ q ).

One possibility is to apply the CWA only to atoms that are completely 'uncontroversial.' For example, in the earlier case, although we might not apply the CWA to either p or q , because they are both controversial (because we know that one of them is true, but not which), we might be willing to apply it to any other atom. This suggests a version of the CWA, which we call the generalized closed-world assumption (GCWA), where KB | = GC α if and only if KB /star | = α , where KB /star is defined as follows:

<!-- formula-not-decoded -->

So an atom p can be assumed to be false only if it is the case that whenever a disjunction of atoms including that atom is entailed by the KB the smaller disjunction without the atom is also entailed. In other words, we will not assume that p is false if an entailed disjunction of atoms including p exists that cannot be reduced to a smaller entailed disjunction not involving p .

For example, suppose that KB is ( p ∨ q ), and consider the atom p . Then it is the case that KB | = ( p ∨ q ), but KB /negationslash| = q . So ¬ p /negationslash∈ KB /star . Similarly, ¬ q /negationslash∈ KB /star . However, consider an atom r . Here it is the case that ¬ r ∈ KB /star , because although KB | = ( r ∨ p ∨ q ), we also have the reduced disjunction KB | = ( p ∨ q ). 6

It is not hard to see that entailments under the GCWA are a subset of those under the CWA, and in particular, that if ¬ p ∈ KB /star , then ¬ p ∈ KB + . Moreover, the GCWA agrees completely with the CWA in those cases where the KB has no disjunctive knowledge, that is, in those cases where KB | = ( q 1 ∨ . . . ∨ qn ) implies that KB | = qi for some i . Finally, unlike the CWA, the GCWA preserves consistency: If KB is consistent then KB /star is also consistent. To summarize, then, the GCWA is a weaker version of the CWA that agrees with the CWA in the absence of disjunctions, but that remains consistent in the presence of disjunctions.

## 11.2.5 Quantifiers and Domain Closure

So far we have only considered the properties of the CWA in terms of sentences without quantifiers. Unfortunately, its most desirable

6 The intuition behind this is as follows: Say that we know that there is a flight from Cleveland either to Dallas or to Houston (but not which one). As a result, we also know that there is a flight from Cleveland to one of Dallas, Houston, or Austin. But because we know that there is definitely a flight to one of the first two, it makes sense, under normal closed-world reasoning, to assume that there is no flight to Austin.

properties do not immediately generalize to sentences with quantifiers. To see why, consider a simple representation language containing a single predicate DirectConnect as before and constants c 1, . . . , cn . If we start with a KB containing only atomic sentences of the form DirectConnect ( ci , cj ), the CWA will add to this a collection of literals of the form ¬ DirectConnect ( ci , cj ). In the resulting KB + , for any pair of constants ci and cj , either DirectConnect ( ci , cj ) is in KB + or ¬ DirectConnect ( ci , cj ) is in KB + .

Let us suppose that there is a city smallTown that has no airport and does not appear in the imagined guide, so that for every cj , ¬ DirectConnect ( cj , smallTown ) is in KB + . Now consider the query, ¬∃ x DirectConnect ( x , smallTown ). Ideally, by closed-world reasoning, this sentence should be entailed: There is no city that has a direct connection to smallTown . However, even under the CWA, neither this sentence nor its negation is entailed: The CWA precludes any of the named cities, c 1, . . . , cn , flying to smallTown , but it does not preclude some other unnamed city doing so. That is, there is a model of KB + where the domain includes a city not named by any ci such that it and the denotation of smallTown are in the extension of DirectConnect . The problem is that the CWA has not gone far enough: Not only do we want to assume that none of the ci have a direct connection to smallTown , we want to assume that no city does so.

Perhaps the easiest way to achieve this effect is to assume that the named constants are the only individuals of interest, in other words, that every individual is named by one of the ci . This leads to a stronger form of closed-world reasoning, which is the closed world assumption with domain closure , and a new form of entailment: KB | = CD α if and only if KB /diamondmath | = α , where

KB /diamondmath = KB + ∪ {∀ x [ x = c 1 ∨ . . . ∨ x = cn ]} , where c 1, . . . , cn , are all the constant symbols appearing in KB.

This is exactly like the CWA, but with the additional assumption that no objects exist apart from the named constants. Returning to the smallTown example, because ¬ DirectConnect ( ci , smallTown ) is entailed under the CWA for every ci , it will follow that ¬∃ x DirectConnect ( x , smallTown ) is entailed under the CWA with domain closure.

The main properties of this extension to the CWA are the following:

KB | = CD ∀ x α iff KB | = CD α x c , for every c appearing in KB; KB | = CD ∃ x α iff KB | = CD α x c , for some c appearing in KB.

This means that the correspondence between entailment conditions and truth conditions now generalizes to quantified sentences. With this

additional completeness assumption, it is the case that KB | = CD α or KB | = CD ¬ α for any α , even with quantifiers. Similarly, the recursive query operation, which reduces queries to the atomic case, now works for quantified sentences as well. This property can also be extended to deal with formulas with equality (and hence all of FOL) by including a unique name assumption , which adds to KB /diamondmath all sentences of the form ( c /negationslash= c ′ ), for distinct constants c and c ′ .

Finally, there is the issue of consistency. First note that domain closure does not rule out the use of function symbols. If we use sentences like ∀ xP ( x ) ⊃ P ( f ( x )), then under the CWA with domain closure, we end up assuming that each term f ( t ) is equal to one of the constants. In other words, even though individuals have unique constant names, they can have other nonconstant names.

However, it is possible to construct a KB that is inconsistent with domain closure in more subtle ways. Consider, for instance, the following:

<!-- formula-not-decoded -->

This KB is consistent and does not even use equality. However, KB /diamondmath is inconsistent. The individual denoted by c cannot be the only instance of P , because the other two sentences in effect assert that there must be another one. It is also possible to have a consistent KB that asserts the existence of infinitely many instances of P , guaranteeing that domain closure cannot be used for any finite set of constants. But these examples are somewhat far-fetched; they look more like formulas that might appear in axiomatizations of set theory than in databases. For 'normal' applications, domain closure is much less of a problem.

## 11.3 CIRCUMSCRIPTION

In general terms, the CWA is the convention that arbitrary atomic sentences are taken to be false by default. Formally, | = C is defined as the entailments of KB + , which is KB augmented by a set of negative literals. For a sentence α to be believed (under the CWA), it is not necessary for α to be true in all models of the KB, but only those that are also models of KB + . In the first-order case, because of the presence of the negated literals in KB + , we end up looking at models of the KB where the extension of the predicates is made as small as possible. This suggests a natural generalization: Consider forms of entailment where the extension of certain predicates (perhaps not all) is as small as possible.

One way to handle default knowledge is to assume that we have a predicate Ab to talk about the exceptional or abnormal cases where

a default should not apply. Instead of saying that all birds fly, we might say:

<!-- formula-not-decoded -->

This can be read as saying that all birds that are not in some way abnormal fly, or more succinctly, that all normal birds fly. 7 Now imagine we have this fact in a KB along with these facts:

Bird ( chilly ), Bird ( tweety ), ( tweety /negationslash= chilly ), ¬ Flies ( chilly ).

The intent here is clear: We would like to conclude by default that Tweety flies, whereas Chilly (the black and white Antarctic bird), of course, does not.

Note, however, that KB /negationslash| = Flies ( tweety ): There are interpretations satisfying the KB where Flies ( tweety ) is false. However, note that in these interpretations, the denotation of Tweety is contained in the extension of Ab . This then suggests a strategy for making default conclusions: As with the CWA, we will only consider certain interpretations of the KB, but in this case, only those where the Ab predicate is as small as possible. In other words, the strategy is to minimize abnormality. Intuitively, the default conclusions are taken to be those that are true in models of the KB where as few of the individuals as possible are abnormal.

In this example, we already know that Chilly is an abnormal bird, but wedonotknowonewayoranotheraboutTweety. Thedefaultassumption we wish to make is that the extension of Ab is only as large as it has to be given what we know; hence it includes Chilly, because it must, but excludes Tweety, because nothing we know dictates that Ab must include her. This is called circumscribing the predicate Ab , and as a whole, the technique is called circumscription .

Note that while Chilly is abnormal in her flying ability, she may be quite normal in having two legs, laying eggs, and so on. This suggests that we do not really want to use a single predicate Ab and not be able to assume any defaults at all about Chilly, but rather have a family of predicates Ab i for talking about the various aspects of individuals. Chilly might be in the extension of Ab 1, but not in that of Ab 2, and so on.

## 11.3.1 Minimal Entailment

Circumscription is intended to be a much more fine-grained tool than the CWA, and because of this and the fact that we wish to apply it in much broader settings, the formalization we use does not involve

7 We are not suggesting that this is exactly what is meant by the sentence, 'Birds fly.'

adding negative literals to the KB. Instead, we characterize a new form of entailment directly in terms of properties of interpretations themselves.

Let P be a fixed set of unary predicates, which we will intuitively understand to be the Ab predicates. Let /Ifractur 1 and /Ifractur 2 be logical interpretations over the same domain such that every constant and function is interpreted the same. So /Ifractur 1 = 〈 D , I 1 〉 and /Ifractur 2 = 〈 D , I 2 〉 . Then we define the relationship, ≤ :

/Ifractur 1 ≤ /Ifractur 2 iff for every P ∈ P , it is the case that I 1 [ P ] ⊆ I 2 [ P ] .

Also, /Ifractur 1 &lt; /Ifractur 2 if and only if /Ifractur 1 ≤ /Ifractur 2 but /Ifractur 2 /negationslash≤ /Ifractur 1. Intuitively, given two interpretations over the same domain, we are saying that one is less than another in this ordering if it makes the extension of all the abnormality predicates smaller. Informally, then, we can think of an interpretation that is less than another as more normal .

With this idea, we can define a new form of entailment | = ≤ (which we call minimal entailment ) as follows:

KB | = ≤ α iff for every interpretation /Ifractur such that /Ifractur | = KB, either /Ifractur | = α or there is an /Ifractur ′ such that /Ifractur ′ &lt; /Ifractur and /Ifractur ′ | = KB.

This is very similar to the definition of entailment itself: We require each interpretation that satisfies KB to satisfy α except that it may be excused when there is another more normal interpretation that also satisfies the KB. Roughly speaking, we do not require α to be true in all interpretations satisfying the KB, but only in the minimal or most normal ones satisfying the KB. 8

Consider, for example, the KB with Tweety and Chilly we defined earlier. As noted, KB /negationslash| = Flies ( tweety ). However, KB | = ≤ Flies ( tweety ). The reason is this: If /Ifractur | = KB but /Ifractur /negationslash| = Flies ( tweety ), then /Ifractur | = Ab ( tweety ). So let /Ifractur ′ be exactly /Ifractur except that we remove the denotation of tweety from the extension of Ab . Then /Ifractur ′ &lt; /Ifractur (assuming P = { Ab } , of course), and /Ifractur ′ | = KB. Thus, in the minimal models of the KB, Tweety is a normal bird: KB | = ≤ ¬ Ab ( tweety ), from which we can infer that Tweety flies. We cannot do the same for Chilly, because in all models of the KB, normal or not, Chilly is an abnormal bird. Note that the only default step in this reasoning was to conclude that Tweety was normal; the rest was ordinary deductive reasoning given what we know about normal birds. This then is the circumscription proposal for formalizing default reasoning.

8 This is a convenient but slightly inaccurate way of putting it. In fact, there may be no 'most normal' models; in pathological cases, we could have an infinite descending chain of ever more normal models. In such cases, the definition would have every sentence minimally entailed, but a more complex account of minimal entailment can be made to do something more reasonable.

Note that, in general, we do not expect the 'most normal' models of the KB all to satisfy exactly the same sentences. Suppose, for example, a KB contains Bird ( c ), Bird ( d ), and ( ¬ Flies ( c ) ∨ ¬ Flies ( d )). Then in any model of the KB the extension of Ab must contain either the denotation of c or the denotation of d . Any model that contains other abnormal individuals (including ones where the denotations of both c and d are abnormal) would not be minimal. Because we need to consider what is true in all minimal models, we see that KB /negationslash| = ≤ Flies ( c ) and KB /negationslash| = ≤ Flies ( d ). In other words, we cannot conclude by default that c is a normal bird, nor that d is. However, what we can conclude by default is that one of them is normal: KB | = ≤ Flies ( c ) ∨ Flies ( d ).

This is very different from the behavior of the CWA. Under similar circumstances, because it is consistent with what is known that c is normal, using the CWA we would add the literal ¬ Ab ( c ), and by similar reasoning, ¬ Ab ( d ), leading to inconsistency. Thus circumscription is more cautious than the CWA in the assumptions it makes about 'controversial' individuals, like those denoted by c and d . However, circumscription is less cautious than the GCWA: The GCWA would not conclude anything about either the denotation of c or d , whereas circumscription is willing to conclude by default that one of them flies.

Another difference between circumscription and the CWA involves quantified sentences. By using interpretations directly rather than adding literals to the KB, circumscription works equally well with unnamed individuals. For example, if the KB contains

∃ x [ Bird ( x ) ∧ ( x /negationslash= chilly ) ∧ ( x /negationslash= tweety ) ∧ InTree ( x ) ] , then with circumscription we would conclude by default that this unnamed individual flies:

∃ x [ Bird ( x ) ∧ ( x /negationslash= chilly ) ∧ ( x /negationslash= tweety ) ∧ InTree ( x ) ∧ Flies ( x ) ] .

The reason here is the same as before: In the minimal models there will be a single abnormal individual, Chilly. This also carries over to unnamed abnormal individuals. If our KB contains the assertion that

∃ x [ Bird ( x ) ∧ ( x /negationslash= chilly ) ∧ ( x /negationslash= tweety ) ∧¬ Flies ( x ) ] , then a model of the KB will be minimal if and only if there are exactly two abnormal individuals: Chilly and the unnamed one. Thus, we conclude by default that

<!-- formula-not-decoded -->

Unlike the CWA and the GCWA, we do not need to name exceptions explicitly to avoid inconsistency. Indeed, the issue of consistency for

circumscription is considerably more subtle than it was for the CWA, and characterizing it precisely remains an open question.

## 11.3.2 The Circumscription Axiom

One of the conceptual advantages of the CWA is that, although it is a form of non-monotonic reasoning, we can understand its effect in terms of ordinary deductive reasoning over a KB that has been augmented by certain assumptions. As we saw earlier, we cannot duplicate the effect of circumscription by simply adding a set of negative literals to a KB.

We can, however, view the effect of circumscription in terms of ordinary deductive reasoning from an augmented KB if we are willing to use so-called second-order logic, that is, logic where we can quantify not only over objects in the domain, but also over relations over the domain. Without going into detail, it is worth observing that for any KB there is a second-order sentence τ such that KB | = ≤ α if and only if KB ∪ { τ } | = α in second-order logic. What is required here of the sentence τ is that it should restrict interpretations to be minimal in the ordering. That is, if an interpretation /Ifractur is such that /Ifractur|= KB, what we need (to get the correspondence with | = ≤ ) is that /Ifractur|= τ if and only if there does not exist /Ifractur ′ &lt; /Ifractur such that /Ifractur ′ | = KB. The idea here (due to John McCarthy) is that instead of talking about another interpretation /Ifractur ′ , we could just as well have said that a smaller extension for the Ab predicates that would also satisfy the KB must not exist. This requires quantification over the extensions of Ab predicates, and is what makes τ second-order.

## 11.3.3 Fixed and Variable Predicates

Although the default assumptions made by circumscription are usually weaker than those of the CWA, there are cases where they appear too strong. Suppose, for example, that we have the following KB:

```
∀ x [ Bird ( x ) ∧¬ Ab ( x ) ⊃ Flies ( x ) ] , Bird ( tweety ), ∀ x [ Penguin ( x ) ⊃ ( Bird ( x ) ∧¬ Flies ( x )) ] .
```

It then follows that ∀ x [ Penguin ( x ) ⊃ Ab ( x ) ] , that is, with respect to flying anyway, penguins are abnormal birds.

The problem is this: To make default assumptions using circumscription, we end up minimizing the set of abnormal individuals. For this KB, we conclude that there are no abnormal individuals at all:

<!-- formula-not-decoded -->

But this has the effect of also minimizing penguins. In the process of wanting to derive the conclusion that Tweety flies, we end up concluding not only that Tweety is not a penguin, which is perhaps reasonable, but also that there are no penguins, which seems unreasonable:

<!-- formula-not-decoded -->

In our zeal to make things as normal as possible, we have ruled out penguins. What would be much better in this case, it seems, is to be able to conclude by default merely that penguins are the only abnormal birds.

One solution that has been proposed is to redefine | = ≤ so that in looking at more normal worlds we do not in the process exclude the possibility of exceptional classes like penguins. What we should say is something like this: We can ignore a model of the KB if there is a similar model with fewer abnormal individuals, but with exactly the same penguins . That is, in the process of minimizing abnormality, we should not be allowed to also minimize the set of penguins. We say that the extension of Penguin remains fixed in the minimization. But it is not as if all predicates other than Ab will remain fixed. In moving from a model /Ifractur to a lesser model /Ifractur ′ where Ab has a smaller extension, we are willing to change the extension of Flies and indeed to conclude that Tweety flies. We say that the extension of Flies is variable in the minimization.

More formally, we redefine ≤ with respect to a set of unary predicates P (understood as the ones to be minimized) and a set of arbitrary predicates Q (understood as the predicates that are fixed in the minimization). Let /Ifractur 1 and /Ifractur 2 be as before. Then /Ifractur 1 ≤ /Ifractur 2 if and only if for every P ∈ P it is the case that I 1 [ P ] ⊆ I 2 [ P ] , and for every Q ∈ Q it is the case that I 1 [ Q ] = I 2 [ Q ] . The rest of the definition of | = ≤ is as before. Taking P = { Ab } and Q = { Penguin } amounts to saying that we want to minimize the instances of Ab holding constant the instances of Penguin . The earlier version of | = ≤ was simply one where Q was empty.

Returning to the example bird KB, there will now be minimal models where there are penguins: KB /negationslash| = ≤ ¬∃ x Penguin ( x ). In fact, a model of the KB will be minimal if and only if its abnormal individuals are precisely the penguins. Obviously the penguins must be abnormal. Conversely, assume to the contrary that in interpretation /Ifractur we have an abnormal individual o who is not one of the penguins. Then construct /Ifractur ′ by moving o out of the extension of Ab and, if it is in the extension of Bird , into the extension of Flies . Clearly, /Ifractur ′ satisfies KB and /Ifractur ′ &lt; /Ifractur . So it follows that

<!-- formula-not-decoded -->

Unfortunately, this version of circumscription still has some serious problems. For one thing, our method of using circumscription requires

us to specify not only which predicates to minimize, but also which additional predicates to keep fixed: We need to be able to figure out somehow beforehand that flying should be a variable predicate, for example, and it is far from clear how.

More seriously, perhaps, KB /negationslash| = ≤ Flies ( tweety ). The reason is this: Consider a model of the KB where Tweety happens to be a penguin; we can no longer find a lesser model where Tweety flies, because that would mean changing the set of penguins, which must remain fixed. What we do get is that

<!-- formula-not-decoded -->

So if we know that Tweety is not a penguin, as in

<!-- formula-not-decoded -->

we then get the desired conclusion. But this is not derivable by default. Even if we add something saying that birds are normally not penguins, as in

<!-- formula-not-decoded -->

Tweety still does not fly, because we cannot change the set of penguins. Various solutions to this problem have been proposed in the literature, but none are completely satisfactory.

In fact, this sort of problem was already there in the background with the earlier version of circumscription. For example, consider the KB we had before with Tweety and Chilly, but this time without ( tweety /negationslash= chilly ). Then, as with the penguins, we lose the assumption that Tweety flies and only get

<!-- formula-not-decoded -->

The reason is that there is a model of the KB with a minimal number of abnormal birds where Tweety does not fly, namely, one where Chilly and Tweety are the same bird. 9 Putting Chilly aside, all it really takes is the existence of a single abnormal bird: If the KB contains ∃ x [ Bird ( x ) ∧ ¬ Flies ( x ) ] , then although we can assume by default that this flightless bird is unique, we have not ruled out the possibility that Tweety is that bird and we can no longer assume by default that Tweety flies.

9 It would be nice here to be able to somehow conclude by default that any two named constants denote distinct individuals. Unfortunately, it can be shown that this cannot be done using a mechanism like circumscription (see Exercise 2).

This means that there is a serious limitation in using circumscription for default reasoning: We must ensure that any abnormal individual is known to be distinct from the other individuals.

## 11.4 DEFAULT LOGIC

In the previous section, we introduced the idea of circumscription as a generalization of the CWA: Instead of minimizing all predicates, we minimize abnormality predicates. Of course, in the CWA section, we looked at it differently: We thought of it as deductive reasoning from a KB that had been enlarged by certain default assumptions, the negative literals that are added to form KB + .

A generalization in a different direction then suggests itself: Instead of adding to a KB all negative literals that are consistent with the KB, we provide a mechanism for specifying explicitly which sentences should be added to the KB when it is consistent to do so. For example, if Bird ( t ) is entailed by the KB, we might want to add the default assumption Flies ( t ), if it is consistent to do so. Or perhaps this should only be done in certain contexts.

This is the intuition underlying default logic . A KB is now thought of as a default theory consisting of two parts, a set F of first-order sentences as usual, and a set D of default rules , which are specifications of what assumptions can be made and when. The job of a default logic is then to specify what the appropriate set of implicit beliefs should be, somehow incorporating the facts in F ; as many default assumptions as we can, given the default rules in D ; and the logical entailments of both. As we will see, defining these implicit beliefs is nontrivial: In some cases, there will be more than one candidate set of sentences that could be regarded as a reasonable set of beliefs (just as there could be multiple preferred extensions in Chapter 10); in other cases, no set of sentences seems to work properly.

## 11.4.1 Default Rules

Perhaps the most general form of default rule that has been examined in the literature is due to Ray Reiter: It consists of three sentences: a prerequisite α , a justification β , and a conclusion δ . The informal interpretation of this triple is that δ should be believed if α is believed and it is consistent to believe β . That is, if we have α and we do not have ¬ β , then we can assume δ . We will write such a rule as 〈 α : β / δ 〉 .

A typical rule is 〈 Bird ( tweety ) : Flies ( tweety ) / Flies ( tweety ) 〉 . This says that if we know that Tweety is a bird, then we should assume that Tweety flies if it is consistent to assume that Tweety flies. This type of

rule, where the justification and conclusion are the same, is called a normal default rule and is by far the most common case. We will sometimes write such rules as Bird ( tweety ) ⇒ Flies ( tweety ). We call a default theory all of whose rules are normal a normal default theory . As we will see, there are cases where nonnormal defaults are useful.

Note that these rules are particular to Tweety. In general, we would like rules that could apply to any bird. To do so, we allow a default rule to use formulas with free variables. A rule like this should be understood as an abbreviation for the set of all its instances (formed by replacing its variables by ground terms). So, for example, 〈 Bird ( x ) : Flies ( x ) / Flies ( x ) 〉 stands for all rules of the form 〈 Bird ( t ) : Flies ( t ) / Flies ( t ) 〉 , where t is any ground term. This will allow us to conclude by default of any bird that it flies without also forcing us to believe by default that all birds fly, a useful distinction.

## 11.4.2 Default Extensions

Given a default theory KB = ( F , D ) , what sentences ought to be believed? We will call a set of sentences that constitute a reasonable set of beliefs given a default theory an extension of the theory. In this subsection, we present a simple and workable definition of extension; in the next, we will argue that sometimes a more complex definition is called for.

For our purposes, a set of sentences E is an extension of a default theory ( F , D ) if and only if for every sentence π ,

<!-- formula-not-decoded -->

Thus, a set of sentences is an extension if it is the set of all entailments of F ∪ /Delta1 , where /Delta1 is a suitable set of assumptions. In this respect, the definition of extension is similar to the definition of the CWA: We add default assumptions to a set of basic facts. Here, the assumptions to be added are those that are applicable to the extension E : An assumption is applicable to an extension if and only if it is the conclusion of a default rule whose prerequisite is in the extension and the negation of whose justification is not. Note that we require α to be in E , not in F . This has the effect of allowing the prerequisite to be believed as the result of other default assumptions, and therefore of allowing default rules to chain. Note also that this definition is not constructive: It does not tell us how to find an E given F and D , or even if there is one or more than one to be found. However, given F and D , the E is completely characterized by its set of applicable assumptions, /Delta1 .

For example, suppose we have the following normal default theory:

<!-- formula-not-decoded -->

We wish to show that there is a unique extension to this default theory characterized by the assumption Flies ( tweety ). To show this, we must first establish that the entailments of F ∪ { Flies ( tweety ) } -call this set E -are indeed an extension according to the definition. This means showing that Flies ( tweety ) is the only assumption applicable to E : It is applicable because E contains Bird ( tweety ) and does not contain ¬ Flies ( tweety ). Moreover, for no other t is Flies ( t ) applicable, because E contains Bird ( t ) additionally only for t = chilly , for which E also contains ¬ Flies ( chilly ). So this E is indeed an extension. Observe that unlike circumscription, we do not require Tweety and Chilly to be distinct to draw the default conclusion.

In arguing that there was a unique extension, we made statements like, 'No matter what assumptions we make, we will never be able to conclude α .' Of course, if E is inconsistent we can conclude anything we want. For example, if we could somehow add the assumption Flies ( chilly ), then we could conclude Bird ( george ). It turns out that such contradictory assumptions are never possible: An extension E of a default theory ( F , D ) is inconsistent if and only if F is inconsistent.

But are there other extensions? Assume that some E ′ is also an extension for some applicable set of assumptions Flies ( t 1), . . . , Flies ( tn ). First observe that no matter what Flies assumptions we make, we will never be able to conclude that ¬ Flies ( tweety ). Thus Flies ( tweety ) must be applicable to E ′ . However, we will not be able to conclude Bird ( t ) for any t other than tweety or chilly . So Flies ( tweety ) is the only applicable assumption, and therefore E ′ must again be the entailments of F ∪ { Flies ( tweety ) } .

## 11.4.3 Multiple Extensions

Now consider the following default theory:

- F = { Republican ( dick ), Quaker ( dick ) }
- D = { Republican ( x ) ⇒¬ Pacifist ( x ), Quaker ( x ) ⇒ Pacifist ( x ) } .

Here, there are two defaults that are in conflict for Dick. There are, correspondingly, two extensions:

1. E 1 is characterized by the assumption Pacifist ( dick ).
2. E 2 is characterized by the assumption ¬ Pacifist ( dick ).

Both of these are extensions, because their assumption is applicable and no other assumption (for any t other than dick ) is. Moreover, there are no other extensions: The empty set of assumptions does not give an extension, because both Pacifist ( dick ) and ¬ Pacifist ( dick ) would be applicable; for any

other potential extension, assumptions would be of the form Pacifist ( t ) or ¬ Pacifist ( t ), none of which are applicable for any t other than dick , because we will never have the corresponding prerequisite Quaker ( t ) or Republican ( t ) in E . Thus, E 1 and E 2 are the only extensions.

Thus, what default logic tells us here is that we may choose to assume that Dick is a pacifist or that he is not a pacifist. On the basis of what we have been told, either set of beliefs is reasonable. As in the case of inheritance hierarchies in Chapter 10, there are two immediate possibilities:

1. a skeptical reasoner will only believe those sentences that are common to all extensions of the default theory;
2. a credulous reasoner will simply choose arbitrarily one of the extensions of the default theory as the set of sentences to believe.

Arguments for and against each type of reasoning have been made. Note that minimal entailment, in giving us what is true in all minimal models, is much more like skeptical reasoning.

In some cases, the existence of multiple extensions is merely an indication that we have not said enough to make a reasonable decision. In the example, we may want to say that the default regarding Quakers should only apply to individuals not known to be politically active. Assuming we have the fact

∀ x [ Republican ( x ) ⊃ Political ( x ) ] , we can replace the original rule with Quaker ( x ) as the prerequisite by a nonnormal one like

<!-- formula-not-decoded -->

Then, for ordinary Republicans and ordinary Quakers, the assumption would be as before; for Quaker Republicans like Dick, we would assume (unequivocally) that they were not pacifists. Note that if we merely say that Republicans are politically active by default , we would again be left with two extensions.

This idea of arbitrating among conflicting default rules is crucial when it comes to dealing with concept hierarchies. For example, suppose we have a KB that contains ∀ x [ Penguin ( x ) ⊃ Birds ( x ) ] , together with two default rules:

<!-- formula-not-decoded -->

If the KB also contains Penguin ( chilly ), we get two extensions: one where Chilly is assumed to fly and one where Chilly is assumed not to fly. Unlike the Quaker Republican example, however, what ought to have happenedhereisclear: The default that penguins do not fly should preempt the more general default that birds fly. In other words, we only want one extension, where Chilly is assumed not to fly. To get this in default logic, it is necessary to encode the penguin case as part of the justification in a nonnormal default for birds:

<!-- formula-not-decoded -->

This is not a very satisfactory solution, because there may be a very large number of interacting defaults to consider:

<!-- formula-not-decoded -->

It is a severe limitation of default logic and indeed of all the default formalisms considered in this chapter that, unlike the inheritance formalism of Chapter 10, they do not automatically prefer the most specific defaults in cases like this.

Now consider the following example. Suppose we have a default theory ( F , D ) , where F is empty and D contains a single nonnormal default 〈 TRUE : p / ¬ p 〉 , where p is any atomic sentence. This default theory has no extensions: If E were an extension, then ¬ p ∈ E if and only if ¬ p is an applicable assumption if and only if ¬ p /negationslash∈ E . This means that with this default rule, there is no reasonable set of beliefs to hold. Having no extension is very different from having a single but inconsistent one, such as when F is inconsistent. A skeptical believer might go ahead and believe all sentences (because every sentence is trivially common to all the extensions), but a credulous believer is stuck (because there are none). Fortunately, this situation does not arise with normal defaults, as it can be proven that every normal default theory has at least one extension.

An even more serious problem is shown in the following example. Suppose we have a default theory ( F , D ) , where F is empty and D contains a normal default p ⇒ p , where again p is atomic. This theory has two extensions, one of which is the set of all valid sentences and the other of which is the set E consisting of the entailments of p . (The assumption p is applicable here, because p ∈ E and ¬ p /negationslash∈ E .) However, on intuitive grounds, this second extension is quite inappropriate. The default rule says that p can be assumed if p is believed. This really should not allow us to conclude by default that p is true any more than a fact saying that p is true if p is true would. It would be much better to end up with a single

extension consisting of just the valid sentences, because there is no good reason to believe p by default.

One way to resolve this problem is to rule out any extension for which a proper subset is also an extension. This works for this example, but fails on other examples. A more complex definition of extension, due to Ray Reiter, appears to handle all such anomalies: Let ( F , D ) be any default theory. For any set S , let /Delta1 ( S ) be the least set containing F , closed under entailment, and satisfying the following:

<!-- formula-not-decoded -->

Then a set E is a grounded extension of ( F , D ) if and only if E = /Delta1 ( E ). This definition is considerably more complex to work with than the one we have considered, but does have some desirable properties, including handling the example correctly and agreeing with the simpler definition on all of the earlier examples.

We will not pursue this version in any more detail except to observe one simple feature: In the definition of /Delta1 ( S ), we test if ¬ β /negationslash∈ S , rather than ¬ β /negationslash∈ /Delta1 ( S ). Had we gone with the latter, the definition of /Delta1 ( S ) would have been this: the least set containing F , closed under entailment, and containing all of its applicable assumptions. Except for the part about 'least set,' this is precisely our earlier definition of extension. So this very small change to how justifications are used in the definition of extension ends up making all the difference.

## 11.5 AUTOEPISTEMIC LOGIC

One advantage circumscription has over default logic is that defaults end up as ordinary sentences in the language (using abnormality predicates). In default logic, although we can reason with defaults, we cannot reason about them. For instance, suppose we have the default 〈 α : β / δ 〉 . It would be nice to say that we also implicitly have the defaults 〈 ( α ∧ α ′ ) : β / δ 〉 and 〈 α : β / ( δ ∨ δ ′ ) 〉 . Similarly, we might want to say that we also have the 'contrapositive' default 〈 ¬ δ : β / ¬ α 〉 . But these questions cannot even be posed in default logic because, despite its name, it is not a logic of defaults at all, as there is no notion of entailment among defaults. On the other hand, default logic deals more directly with what it is consistent to assume, whereas circumscription forces us to handle defaults in terms of abnormalities. The consistency in default logic is, of course, relative to what is currently believed. This suggests another approach to default reasoning where, like circumscription, defaults are represented as sentences, but like default logic, these sentences talk about what it is consistent to assume.

Roughly speaking, we will represent the default about birds, for example, by

Any bird that can be consistently believed to fly does fly.

Giventhatbeliefs (as far as we are concerned) are closed under entailment, then a sentence can be consistently believed if and only if its negation is not believed. So we can restate the default as

Any bird not believed to be flightless flies.

To encode defaults like these as sentences in a logic, we extend the FOL language to talk about belief directly. In particular, we will assume that for every formula α , there is another formula B α to be understood informally as saying ' α is believed to be true.' The B should be thought of as a new unary connective (like negation). Defaults, then, are represented by sentences like

<!-- formula-not-decoded -->

For this to work, it must be the case that saying that a bird is believed to be flightless is not the same as saying that the bird is flightless. Suppose, for example, that we know that either bird a or bird b is flightless, but we do not know which. 10 In this case, we know that one of them is flightless, but neither of them is believed to be flightless. Because we imagine reasoning using sentences like these, we will be reasoning about birds, of course, but also about what we believe about birds . The fact that this is a logic about our own beliefs is why it is called autoepistemic logic .

## 11.5.1 Stable Sets and Expansions

As usual, our primary concern is to determine a reasonable set of beliefs in the presence of defaults. With autoepistemic logic, the question is the following: Given a KB that contains sentences using the B operator, what is a reasonable set of beliefs to hold? To answer this question, we begin by examining some minimal properties we expect any set of beliefs E to satisfy. We call a set E stable if and only if it satisfies these three properties:

1. Closure under entailment: if E | = α , then α ∈ E .
2. Positive introspection: if α ∈ E , then B α ∈ E .
3. Negative introspection: if α /negationslash∈ E , then ¬ B α ∈ E .

10 As we have been doing throughout the book, we use 'know' and 'believe' interchangeably. Unless otherwise indicated, 'believe' is what is intended, and 'know' is used for stylistic variety.

So first, we want E to be closed under entailment. Because we have not yet defined entailment for a language with B operators, we take this simply to mean ordinary logical entailment, where we treat

<!-- formula-not-decoded -->

as if it were something like

<!-- formula-not-decoded -->

where Q is a new predicate symbol.

The other two properties of a stable set deal with the B operator. They ensure that if α is believed then so is B α , and if α is not believed then ¬ B α is believed. These are called introspection constraints, because they deal with beliefs about beliefs.

Given a KB, there will be many stable sets E that contain it. In deciding what sentences to believe, we want a stable set that contains the entailments of the KB and the appropriate introspective beliefs, but nothing else. This is called a stable expansion of the KB and its formal definition, due to Robert Moore, is this: A set E is a stable expansion of KB if and only if for every sentence π it is the case that

<!-- formula-not-decoded -->

This is a familiar pattern: The implicit beliefs E are those sentences that are entailed by KB ∪ /Delta1 , where /Delta1 is a suitable set of assumptions. In this case, the assumptions are those arising from the introspection constraints.

To see how this leads to default reasoning, suppose we a have a KB that consists of the following:

<!-- formula-not-decoded -->

Let's consider the consequences of this KB informally. First, we see that there is no way to conclude ¬ Flies(tweety) : ¬ Flies(tweety) is not explicitly in the knowledge base, and there is no rule that would allow us to conclude it, even by default (the conclusion of our one rule is of the form Flies( x ) ). This means that if E is a stable expansion of the KB, it will not include this fact. But because of our negative introspection property, a stable expansion that did not include the fact ¬ Flies(tweety) would include the assumption, ¬ B ¬ Flies ( tweety ). 11 Now, given this assumption, and the

11 This really is an assumption, because ¬ B ¬ Flies(tweety) does not follow from what is in the KB; the KB does not specify one way or another.

fact that ∀ x [ Bird ( x ) ∧ ¬ B ¬ Flies ( x ) ⊃ Flies ( x ) ] is in the KB, we conclude Flies ( tweety ) using ordinary logical entailment. In autoepistemic logic, default assumptions are typically of the form ¬ B α , and new default beliefs about the world, like Flies ( tweety ), are deduced from these assumptions.

## 11.5.2 Enumerating Stable Expansions

The previous section illustrated informally how the notion of a stable expansion of a knowledge base can account for default reasoning of a certain sort. To be more precise, and show that the KB does in fact have a stable expansion containing Flies ( tweety ) and that it is unique, we will consider the simpler propositional version of the definition and show howtoenumerate stable expansions. In the propositional case, we replace the sentence,

<!-- formula-not-decoded -->

by all of its instances, as we did with default rules in the previous section. Let us call a sentence objective if it does not contain any B operators. The first thing to observe is that in the propositional case a stable expansion is completely determined by its objective subset; the nonobjective part can be reconstructed using the two introspection constraints and logical entailment.

So imagine that we have a KB that contains objective and nonobjective sentences, where B α 1, B α 2, . . . , B α n are all the B formulas mentioned. Assume for simplicity that all the α i are objective. If we knew which of the B α i formulas were true in a stable expansion, we could calculate the objective part of that stable expansion using ordinary logical reasoning. The procedure we will use is to guess nondeterministically which of the B α i formulas are true, and then check whether the result makes sense as the objective part of a stable expansion: If we guessed that B α i was true, we need to confirm that α i is entailed; if we guessed that B α i was false, we need to confirm that α i is not entailed. A more precise version of this procedure is shown in Figure 11.1. Observe that using this procedure we can generate at most 2 n stable expansions.

To see this procedure in action, consider a propositional version of the flying bird example. In this case, our KB is

Bird ( chilly ), Bird ( tweety ), ¬ Flies ( chilly ),

[ Bird ( chilly ) ∧¬ B ¬ Flies ( chilly ) ⊃ Flies ( chilly ) ] .

[ Bird ( tweety ) ∧¬ B ¬ Flies ( tweety ) ⊃ Flies ( tweety ) ] ,

There are two subformulas with B operators, B ¬ Flies ( tweety ) and B ¬ Flies ( chilly ), and so at most 2 2 = 4 stable expansions. For each constant c , if B ¬ Flies ( c ) is true, then [ Bird ( c ) ∧ ¬ B ¬ Flies ( c ) ⊃ Flies ( c ) ]

input: a propositional KB, containing subformulas B α 1, B α 2, . . . , B α n output: the objective part of a stable expansion of the KB

1. Replace each B α i in KB by either TRUE or ¬ TRUE.
2. Simplify, and call the resulting objective knowledge base KB ◦ .
3. If B α i was replaced by TRUE, confirm that KB ◦ | = α i ; if B α i was replaced by ¬ TRUE, confirm that KB ◦ /negationslash| = α i .
4. If the condition is confirmed for every B α i , then return KB ◦ , whose entailments form the objective part of a stable expansion.

## ■ FIGURE 11.1

A Procedure to Generate Stable Expansions simplifies to TRUE; if B ¬ Flies ( c ) is false, then the sentence simplifies to [ Bird ( c ) ⊃ Flies ( c ) ] , which will reduce to Flies ( c ), because the KB contains Bird ( c ). So, our four cases are these:

1. B ¬ Flies ( tweety ) true and B ¬ Flies ( chilly ) true, for which KB ◦ is

Bird ( tweety ), Bird ( chilly ), ¬ Flies ( chilly ).

This is the case because the two implications each simplify to TRUE. Then, following Step 3, for each of the two B α i formulas, which were replaced by TRUE, we need to confirm that the α i are entailed by KB ◦ . KB ◦ does not entail ¬ Flies ( tweety ). As a result, this is not a stable expansion.

2. B ¬ Flies ( tweety ) true and B ¬ Flies ( chilly ) false, for which KB ◦ is

Bird ( tweety ), Bird ( chilly ), ¬ Flies ( chilly ), Flies ( chilly ).

Following Step 3, we need to confirm that KB ◦ entails ¬ Flies ( tweety ) and that it does not entail ¬ Flies ( chilly ). Because KB ◦ entails ¬ Flies ( chilly ), this is not a stable expansion (actually, this KB fails on both counts).

3. B ¬ Flies ( tweety ) false and B ¬ Flies ( chilly ) true, for which KB ◦ is

Bird ( tweety ), Bird ( chilly ), ¬ Flies ( chilly ), Flies ( tweety ).

Step 3 tells us to confirm that KB ◦ entails ¬ Flies ( chilly ) and does not entail ¬ Flies ( tweety ). In this case, we succeed on both counts, and this characterizes a stable expansion.

4. Finally, B ¬ Flies ( tweety ) false and B ¬ Flies ( chilly ) false, for which KB ◦ is

Bird ( tweety ), Bird ( chilly ), ¬ Flies ( chilly ), Flies ( tweety ), Flies ( chilly ).

Because KB ◦ entails ¬ Flies ( chilly ), this is not a stable expansion.

Thus, this KB has a unique stable expansion, and in this expansion, Tweety flies.

As another example, we can use the procedure to show that the KB consisting of the sentence ( ¬ B p ⊃ p ) has no stable expansion: If B p is false, then the KB ◦ is p , which entails p ; conversely, if B p is true, then KB ◦ is TRUE, which does not entail p . So there is no stable expansion.

Similarly, we can use the procedure to show that the KB consisting of the sentences ( ¬ B p ⊃ q ) and ( ¬ B q ⊃ p ) has exactly two stable expansions: If B p is true and B q false, the KB ◦ is p , which entails p and does not entail q , and so this is the first stable expansion; symmetrically, the other stable expansion is when B p is false and B q true; if both are true, the KB ◦ is TRUE, which neither entails p nor q , and if both are false, the KB ◦ is ( p ∧ q ), which entails both.

It is worth noting that as with default logic, in some cases this definition of stable expansion may not be strong enough. Consider, for example, a KB consisting of a single sentence, ( B p ⊃ p ). Using the procedure, we can see that there are two stable expansions: one that contains p and one that does not. Intuitively it seems like the first expansion is inappropriate: The only possible justification for believing p is B p itself. As in the default logic case, it seems that the assumption is not properly grounded.

A new definition of stable expansion (due to Kurt Konolige) has been proposed to deal with this problem: A set of sentences is a minimal stable expansion if and only if it is a stable expansion that is minimal in its objective sentences. In the earlier example, only the stable expansion not containing p would be a minimal stable expansion. However, further examples suggest that an even stronger definition may be required, resulting in an exact correspondence between stable expansions and the grounded extensions of default logic.

## 11.6 CONCLUSION

In this chapter, we have examined four different logical formalisms for default reasoning. Although each of them does the job in many cases, they each have drawbacks of one sort or another. Getting a logical account of default reasoning that is simple, broadly applicable, and intuitively

correct remains an open problem, unfortunately. In fact, because so much of what we know involves default reasoning, it is perhaps the open problem in the whole area of knowledge representation. Not surprisingly, much of the theoretical research over the last twenty years has been on this topic.

## 11.7 BIBLIOGRAPHIC NOTES

Default reasoning and, in general, nonmonotonic reasoning are covered in most textbooks on AI. Books devoted to nonmonotonic reasoning include those by Antoniou [13], Łukaszewicz [261], Marek and Truszczy´ nski [267], and Brewka et al. [57]. Besnard [28] concentrates on default logic. Ginsberg edited an early collection of readings in nonmonotonic reasoning [157]. For an early overview, see Reiter [344].

The closed-world assumption is due to Reiter [345], as were the domain closure assumption and unique names assumption [341]. The generalized closed-world assumption was suggested by Minker [290]. Circumscription and minimal entailment were introduced by McCarthy [278, 279] (see also the work of Lifschitz [249, 250, 253] and McCarthy [280]). Default logic was developed by Reiter [342, 343]. An alternative formulation is given by Poole [330]. This idea was extended by Brewka [55] (see also [56]). Autoepistemic logic was introduced by Moore [295, 296, 298]. Konolige [222] and Marek and Truszczy´ nski [266] relate autoepistemic logic to default logic.

A semantics for negation as failure was proposed by Clark [70]. The work by Kraus, Lehmann, and Magidor investigates the notion of nonmonotonic consequence relations [227]. This type of work is also considered by Schlecta [367]. Makinson [262] relates nonmonotonic logics to classical logics.
