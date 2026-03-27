# Knowiedge Representation and Reasoning

## THE TRADEOFF BETWEEN EXPRESSIVENESS AND TRACTABILITY

The focus of our exploration thus far has been the detailed investigation of a number of representational formalisms aimed at various uses or applications. Each had its own features, usually knit together in a cohesive whole that was justified by a particular point of view on the world (e.g., object-oriented, or procedural, or rule-based). Many of the formalisms we discussed can be viewed as extensions to a bare knowledge representation formalism based on FOL. Even features like defaults or probabilities can be thought of as additions to a basic FOL framework.

As we have proceeded through the discussion, lurking in the background has been a nagging question: Because, in the end, we would like to be able to formally represent anything that can be known, why not strive for a highly expressive language, one that includes all of the features we have seen so far? Or even more generally, why do we not attempt to define a formal knowledge representation language that is coextensive with a natural language like English? 1

The answer is the linchpin of the art of practicing knowledge representation: Although such a highly expressive language would certainly be desirable from a representation standpoint, it leads to serious difficulties from a reasoning standpoint. If all we cared about was to formally represent knowledge in order to be able to prove occasional properties about it by hand, then perhaps we could go ahead. But if we are thinking of

1 Although we will not attempt to define the expressiveness of a language precisely, we can think of it intuitively as measured by the subset of English we can properly encode.

using a mechanical reasoning procedure to manipulate the expressions of this language, especially in support of reasoning by an artificial agent, then we need to worry about what we can do with them in a reasonable amount of time. As we will see in this chapter, reasoning procedures that seem to be required to deal with more expressive representation languages do not appear to work well in practice. A fundamental fact of life is that there is a tradeoff between the expressiveness of the representation language and the computational tractability of the associated reasoning task. 2

In this chapter, we will explore this issue in detail. We will begin with a simple description language of the sort considered in Chapter 9 and show how a very small change in its expressiveness completely changes the sort of reasoning procedure it requires. Then we will consider the idea of languages more limited than FOL and what seems to happen as they are generalized to full FOL. We will see that 'reasoning by cases' in various forms is a serious concern, and that one extreme way to guarantee tractability is to limit ourselves to representation languages where only a single 'case' is ever considered. Finally, we will see that there is still room to maneuver and that even limited representation languages can be augmented in various ways to make them more useful in practice. Indeed, it can be argued that much of the research that is concerned with both knowledge representation and reasoning is concerned with finding interesting points in the tradeoff between tractability and expressiveness.

It is worth noting before beginning, however, that the topic of this chapter is somewhat controversial. People, after all, are able to reason with what they know, even if much of what they know comes from hearing or reading sentences in seemingly unrestricted natural language. How is this possible? For one thing, people do not naturally explore all and only the logical consequences of what they know. This suggests that one way of dealing with the tradeoff is to allow very expressive languages, but to preserve tractability by doing a form of reasoning that is somehow less demanding. Researchers have proposed alternative logical systems with weaker notions of entailment, which might be candidates for exploration of limited reasoning with expressive representation languages. However, because the tradeoff between expressiveness and complexity is so fundamental to the understanding of knowledge representation and reasoning, we will here concentrate on that issue and leave aside the consideration of weak logics.

2 Although we will not attempt to define the tractability of a reasoning task precisely, we will assume (as we have done throughout) that any reasoning task whose execution time scales exponentially with the size of the KB is intractable.

## 16.1 A DESCRIPTION LOGIC CASE STUDY

To illustrate the tradeoff between expressiveness and tractability most clearly, we begin by examining a very concrete case involving description logics and the subsumption task, as discussed in Chapter 9. We will present a new description logic language called FL and a subset of it called FL -, and show that what is needed to calculate subsumption is quite different in each case.

## 16.1.1 Two Description Logic Languages

As with DL in Chapter 9, the FL language consists of concepts and roles (but no constants) and is defined by the following grammar:

- ■ every atomic concept is a concept;
- ■ if r is a role and d is a concept, then [ ALL r d ] is a concept;
- ■ if r is a role, then [ EXISTS 1 r ] is a concept;
- ■ if d 1 . . . dn are concepts, then [ AND d 1 . . . dn ] is a concept;
- ■ every atomic role is a role;
- ■ if r is a role and d is a concept, then [ RESTR r d ] is a role.

There is one simple difference between FL and a variant that we will call FL -: The grammar for the FL -language is the same as for FL , but without the RESTR operator.

As usual, concepts can be thought of as 1-place predicates and roles as 2-place predicates. Unlike in DL , both concepts and roles here can be either atomic (with no internal structure) or nonatomic, indicated by an operator (like ALL or RESTR ) with arguments. As an aside, note that we will use [ SOME r ] as a shorthand for [ EXISTS 1 r ].

The meaning of all the operators except for RESTR was explained in Chapter 9. The RESTR operator is intended to denote a restricted role . For example, if :Child is a role (to be filled by a person who is a child of someone), then [ RESTR :Child Female ] is also a role (to be filled by a person who is a daughter of someone). It is important then to distinguish clearly between the following two concepts:

[ AND Person [ ALL :Child [ AND Female Student]]]

[ AND Person [ ALL [ RESTR :Child Female] Student]]

The first describes a person whose children are all female students; the second describes a person whose female children are all students. In the second case, nothing is said about the male children, if there are any.

Formally, the semantics for FL is like that of DL . The interpretation mapping I is required to satisfy one additional requirement for RESTR :

- ■ I [[ RESTR r d ]] = {〈 x , y 〉 ∈ D × D | 〈 x , y 〉 ∈ I [ r ] , and y ∈ I [ d ]} .

Thus, the set of [ RESTR :Child Female ] relationships is defined to be the set of child relationships where the child in question is female. With this definition in place, subsumption for FL is as before: d 1 subsumes d 2 (given an empty KB) if and only if for every interpretation 〈 D , I 〉 , I [ d 1 ] is a superset of I [ d 2 ] .

## 16.1.2 Computing Subsumption

As we have seen, the principal form of reasoning in description logics is the calculation of subsumption. We begin by considering this reasoning task for expressions in FL -, where we can use a procedure very similar to the one for DL :

- ■ first put the expressions into an equivalent normal form,

<!-- formula-not-decoded -->

where ai are atomic concepts, the ri and si are atomic roles, and the di are themselves concept expressions in normal form;

- ■ to see if normal form expression d subsumes normal form expression d ′ , we check that for every part of d there is a matching part in d ′ :
- -for every a , if a ∈ d , then a ∈ d ′ ;
- -for every [ ALL s e ] ∈ d , there is an [ ALL s e ′ ] ∈ d ′ , such that e recursively subsumes e ′ .
- -for every r , if [ SOME r ] ∈ d , then [ SOME r ] ∈ d ′ ;

This procedure can be shown to be sound and complete for FL -: It returns with success if and only if the concept d subsumes d ′ according to the definition (with interpretations). Furthermore, it is not hard to see that the procedure runs quickly: Conversion to normal form can be done in O ( n 2 ) time, where n is the length of the concept expression, and the structural matching part requires at worst scanning d ′ for each part of d , and so is again O ( n 2 ).

But let us now consider subsumption for all of FL , including the RESTR operator. Here we see that subsumption is not so easy. Consider,

for example, the following two descriptions:

[ ALL [ RESTR

:Friend [ AND Male Doctor]]

[ AND Tall Rich]]

and

[ AND [ ALL [ RESTR

:Friend Male]

[ AND Tall Bachelor]]

[ ALL

[

RESTR :Friend Doctor]

[ AND Rich Surgeon]]].

It is not hard to see that the first subsumes the second: Looking at the second expression, if all your male friends are tall bachelors and all your doctor friends are rich surgeons, then it follows that all your male doctor friends are both tall and rich. On the other hand, we cannot settle the subsumption question by finding a matching part in the second concept for each part in the first. The interaction among the parts is more complicated than that. Similarly, a description like

[ SOME [ RESTR r [ AND a b ]]]

subsumes one like

[ AND [ SOME [ RESTR r [ AND c d ]]]

[ ALL [ RESTR r c ] [ AND a e ]]

[ ALL [ RESTR r [ AND d e ]] b ]]

even though we have to work through all the parts of the second one to see why.

Because of possible interactions among the parts, the sort of reasoning that is required to handle FL appears to be much more complex than the structural matching sufficient for FL -. Is this just a failure of imagination on our part, or is FL truly harder to reason with? In fact, it can be proven that subsumption in FL is as difficult as proving the unsatisfiability of propositional formulas: There is a polynomial-time function /Omega1 that maps CNF formulas into concept expressions of FL that has the property that for any two CNF formulas α and β , ( α ⊃ β ) is valid if and only if /Omega1 ( α ) is subsumed by /Omega1 ( β ). Because ( α ⊃ ( p ∧ ¬ p )) is valid if and only if α is unsatisfiable, it follows that a procedure for FL subsumption could be used to check whether a CNF formula is unsatisfiable. Because it is believed that no good algorithm exists for computing unsatisfiability for CNFformulas, it follows that no good algorithm exists for FL expressions either.

The moral: Even small doses of expressive power-in this case adding one natural, role-forming operator-can come at a significant computational price.

This raises a number of interesting questions that are central to the knowledge representation enterprise:

1. What properties of a representation language affect or control its computational difficulty?
2. How far can expressiveness be pushed without losing the prospect of good (or at least nonexponential) algorithms?
3. When are inexpressive but tractable representation languages sufficient for the purposes of knowledge representation and reasoning?

Although these questions remain largely unanswered, some progress has been made on them. As we will see, reasoning by cases is a major source of computational intractability. As for description logics, the space of possible languages has been explored extensively, together with proofs about which combinations of operators preserve tractability.

Finally, as for making do with inexpressive languages, this is a much more controversial topic. For some researchers, anything less than 'English' is a cop-out and inappropriate for AI research; others are quite content to look for inexpressive languages tailored to applications, although they might prefer to call this, 'exploiting constraints in the application domain,' rather than the more negative sounding, 'getting by with an expressively limited language.' As we will see, there is indeed significant mileage to be gained by looking for reasoning tasks that can be formulated in limited but tractable representation languages and then making efforts to extend them as necessary.

## 16.2 LIMITED LANGUAGES

The main idea in the design of useful limited languages is that there are reasoning tasks that can be easily formulated in terms of FOL entailment, that is, in terms of whether or not KB | = α , but that can also be solved by special-purpose methods because of restrictions on the KB or on α .

A simple example of this is Horn clause entailment. We could obviously use full Resolution to handle Horn clauses, but there is no need to, because SLD Resolution offers a much more focused search. In fact, in the propositional case, we know that there is a procedure guaranteed to run in linear time for doing the reasoning, whereas a full Resolution procedure need not and likely would not do as well.

A less obvious example of a limited language is provided by description logics in general. It is not hard to formulate subsumption in terms of FOL entailment. We can imagine introducing predicate symbols for concept expressions and writing meaning postulates for them in FOL. For example, for the concept

<!-- formula-not-decoded -->

we introduce the predicate symbol P and the meaning postulate

<!-- formula-not-decoded -->

This has the effect of defining P to be anything that satisfies the stated property. If we have two concept descriptions and introduce two predicate symbols P and Q , along with two meaning postulates µ P and µ Q , it is clearly the case that the first concept is subsumed by the second if and only if

<!-- formula-not-decoded -->

So if we wanted to, we could use full Resolution to calculate concept subsumption. But as we saw, for some description logic languages (like FL -), there are very good subsumption procedures. It would be extremely awkward to try to coax this efficient structure-matching behavior out of a general-purpose Resolution procedure.

As a third and final example, consider linear equations. Let E be the usual Peano axioms of arithmetic written in FOL:

<!-- formula-not-decoded -->

and so on. From this we can derive, for example, that

<!-- formula-not-decoded -->

That is, even though we cannot formalize all of arithmetic within FOL, we can do enough of it to use Resolution (with some form of answer extraction) to solve systems of linear equations. But there is a much better way, of course: the Gauss-Jordan method with back substitution. For the example, we subtract the second equation ( x -y = 1) from the first ( x + 2 y = 4) to derive that 3 y = 3; we divide both sides by 3 to get y = 1; we substitute this value of y in the first equation to get x = 2. In general,

a set of n linear equations can be solved by this method in O ( n 3 ) steps, whereas the Resolution procedure can offer no such guarantee.

This idea of limited languages obviously generalizes: It will always be advantageous to use a special-purpose reasoning procedure when one exists even if a general-purpose procedure like Resolution is applicable.

## 16.3 WHAT MAKES REASONING HARD?

So when do we expect not to be able to use a specialized procedure to advantage? Suppose that instead of having a system of linear equations, our reasoning task started with the following formulas: 3

<!-- formula-not-decoded -->

We can still show using Resolution that this implies that y &gt; 0. But if we wanted to use an efficient procedure like Gauss-Jordan to draw this conclusion, we would have to split the problem into two cases:

Given x + 2 y = 4 and x -y = 1, we infer using Gauss-Jordan that y = 1, and so y &gt; 0. Given 3 x -y = 7 and x -y = 1, we infer using Gauss-Jordan that y = 2, and so y &gt; 0.

Either way, we conclude that y &gt; 0.

Reasoning this way may still be better than using Resolution. But what if we have two disjunctions to consider, ( e 1 ∨ f 1) ∧ ( e 2 ∨ f 2), where the ei and f i are equations? Then we would have four cases to consider. If we had n disjunctions

<!-- formula-not-decoded -->

we would need to call the Gauss-Jordan method 2 n times to see what follows. For even a modestly sized formula of this type-say when n is 30-this method is no longer feasible, even though the underlying Gauss-Jordan procedure is efficient. Thus, special-purpose reasoning methods will not help us if we are forced to reason by cases and invoke these procedures exponentially often.

But can we avoid this type of case analysis? Unfortunately, it seems to be demanded by languages like FOL. The constructs of FOL are ideally

3 Of course, we would not expect to find a disjunction in a textbook on mathematical equations.

suited to expressing incomplete knowledge . Consider what we can say in FOL:

1. In ( blockA , box ) ∨ In ( blockB , box ) Either block A or block B is in the box. But which one?
2. ¬ In ( blockC , box ) Block C is not in the box. But where is it?
3. ∃ x . In ( x , box ) Something is in the box. But what is it?
4. ∀ x . In ( x , box ) ⊃ Light ( x ) Everything in the box is light (in weight). But what are the things in the box?
5. heaviestBlock /negationslash= blockA The heaviest block is not block A. But which block is the heaviest block?
6. heaviestBlock = favorite ( john ) The heaviest block is also John's favorite. But what block is this?

In all cases, the logical operators of FOL allow us to express knowledge in a way that does not force us to answer the questions posed in italics. In fact, we can understand the expressiveness of FOL not in terms of what it allows us to say, but in terms of what it allows us to leave unsaid .

From a reasoning point of view, however, the problem is that if we know that block A or block B is in the box, but not which, and we want to consider what follows from this and what the world must be like, we have to somehow cover the two cases. Again, the trouble with cases is that they multiply together, and so very quickly there are too many of them to enumerate. 4 Not too surprisingly then, the limited languages we have examined (Horn clauses, description logics, linear equations) do not allow this form of incomplete knowledge to be represented.

This then suggests a general direction to pursue to avoid intractability: Restrict the contents of a KB somehow so that reasoning by cases is not required.

4 This is not to suggest that we are required to enumerate the cases to reason correctly. Indeed, whether we need a reasoning procedure that scales with the number of cases remains open, and is perhaps the deepest open problem in computer science.

One natural question along these lines is this: Is complete knowledge sufficient to ensure tractability? That is, if for every sentence α we care about the KB entails α or the KB entails ¬ α , can we efficiently determine which? The answer unfortunately is no ; a proof is beyond the scope of this book, but an informal argument is that if we have a KB like

<!-- formula-not-decoded -->

then we have a KB with complete knowledge about p and q , because it only has one satisfying interpretation. 5 But we need to reason carefully with the entire KB to come to this conclusion and determine, for example, that q is entailed.

## 16.4 VIVID KNOWLEDGE

We saw in the previous section that one way to keep reasoning tractable is to somehow avoid reasoning by cases. Unfortunately, we also saw that merely insisting on complete knowledge in a KB was not enough. In this section, we will consider an additional restriction that will be sufficient to guarantee the tractability of reasoning.

We begin with the propositional case. One property we do have for a KB with complete knowledge is that if it is satisfiable at all, then it is satisfied by a unique interpretation. To see this, suppose that KB has complete and consistent knowledge, and define the interpretation /Ifractur such that for any atom p , /Ifractur | = p if and only if KB | = p . Now consider any other interpretation /Ifractur ′ that satisfies KB. If KB | = p , it follows that /Ifractur ′ | = p ; furthermore, because KB is complete, if KB /negationslash| = p , then KB | = ¬ p , and so it follows that /Ifractur ′ | = ¬ p , and thus that, /Ifractur ′ /negationslash| = p . Therefore, /Ifractur and /Ifractur ′ agree on all atoms, and so are the same interpretation.

It follows by this argument that if a KB has complete and consistent knowledge (for some vocabulary), then there is an interpretation /Ifractur such that for any sentence α , KB | = α if and only if /Ifractur | = α . In other words, there is a (unique) interpretation such that the entailments of the KB are nothing more than the sentences true in that interpretation. Because calculating what is true in an interpretation is such a simple matter once we are given the interpretation, we find that calculating entailments in this case will be easy too. The problem, as we saw in the previous section, is that it may be difficult to find this interpretation. The simplest way, then,

5 It can be shown that finding a satisfying interpretation for a set of clauses that has at most one satisfying interpretation, although not NP-hard, is still unlikely to be solvable in polynomial time.

to ensure tractability of reasoning is to insist that a KB with complete and consistent knowledge wear this unique interpretation on its sleeve.

In the propositional case, then, we define a KB to be vivid if and only if it is a complete and consistent set of literals (over some vocabulary). A KB in this form exhibits the unique satisfying interpretation in a very obvious way. To answer queries with such a KB we need only use the positive literals in the KB, as we did with the CWA in Chapter 11. In fact, a vivid KB is simply one that has the CWA built in.

In the first-order case, we will do exactly the same, and base our definition on the first-order version of the CWA. We say that a first-order KB is vivid if and only if for some finite set KB + of positive function-free ground literals it is the case that

```
KB = KB + ∪ {¬ p | p is atomic and KB /negationslash| = p } ∪ { ( ci /negationslash= cj ) | ci , cj are distinct constants } ∪ {∀ x [ x = c 1 ∨ . . . ∨ x = cn ] , where the ci are all the constants in KB + } .
```

So a KB that is vivid has the CWA built in; no further assumptions are necessary. For a KB of this form, we get a simple recursive algorithm for determining whether KB | = α , just as we did with the CWA:

1. KB | = ( α ∧ β ) iff KB | = α and KB | = β ;
2. KB | = ( α ∨ β ) iff KB | = α or KB | = β ;
3. KB | = ¬ α iff KB /negationslash| = α ;
4. KB | = ∃ x α iff KB | = α x c , for some c appearing in KB;
5. KB | = ( a = b ) iff a and b are the same constants;
6. if α is atomic, then KB | = α iff α ∈ KB + .

Notice that the algorithm for determining what is entailed by a vivid KB is just database retrieval over the KB + part. Only this part of the KB is actually needed to answer queries, and could be stored in a collection of database relations. The rest of the KB is not needed to answer questions, but is there to ensure that the recursive algorithm is correct.

## 16.4.1 Analogues, Diagrams, Models

One interesting aspect of this definition of a vivid KB is how well it accounts for what is called analogical , diagrammatic , or model-based reasoning.

It is often argued that a form of reasoning that is even more basic than reasoning with sentences representing knowledge about some world (as we consider in this book) is reasoning with models representing worlds directly. Instead of reasoning by asking what is entailed by a collection of sentences, we are presented with a model or a diagram of some sort and we reason by asking ourselves if a sentence is satisfied by the model or holds in the diagram.

Here is the type of example that is used to argue for this form of reasoning: Imagine the president of the United States standing directly beside the prime minister of Canada. It is observed that people have a hard time thinking about this scene without either imagining the president as being on the left or the prime minister as being on the left. In a collection of sentences representing beliefs about the scene, we could easily leave out who is on the left. But in a model or diagram of the scene, we cannot represent the leaders as being beside each other without also committing to this and other visually salient properties of the scene.

This constraint on how we seem to think about the world has led many to conclude that reasoning with models or diagrams is somehow a more basic and fundamental form of reasoning than the manipulation of sentences.

But viewed another way, it can be argued that what we are really talking about is a form of reasoning where certain kinds of properties of the world cannot be left unspecified and must be spelled out directly in the representation. A vivid KB can in fact be viewed as a model of the world in just this sense. In fact, there is clear structural correspondence between a vivid KB and the world it represents knowledge about:

- ■ for each object of interest in the world, there is exactly one constant in KB + that stands for that object;
- ■ for each relationship of interest in the world, there is a corresponding predicate in the KB such that the relationship holds among certain objects in the world if and only if the predicate with the constants as arguments is an element of KB + .

In this sense, KB + is an analogue of the world it represents knowledge about.

Note that this close correspondence between the structure of a KB and the world it represents knowledge about does not hold in general. For example, if a KB consists of the sentences { P ( a ), Q ( b ) } , it might be talking about a world where there are five objects, two of which satisfy property P and four of which satisfy Q . On the other hand, if we have a vivid KB where KB + is { P ( a ), Q ( b ) } , then we must be talking about a world with exactly two objects, one of which satisfies P and the other of which satisfies Q . In the propositional case, we said that a vivid KB was uniquely satisfied; in the first-order case, a vivid KB is not uniquely

satisfied, but all of the interpretations that satisfy it look the same-they are isomorphic.

The result of this close correspondence between the structure of a vivid KBand the structure of its satisfying interpretations is that many reasoning operations are much simpler on a vivid KB than they would be in a general setting. Just as, given a model of a house, we can find out how many doors the house has by counting them in the model, given a vivid KB, we can find out how many objects have a certain property by counting how many constants have the property. Similarly, we can represent changes to the world directly by changes to the analogue KB + , adding or removing elements just as we did with the procedural representations in Chapter 6.

## 16.5 BEYOND VIVID

While vivid knowledge bases seem to provide a platform for tractable reasoning, they are quite limited as representations of knowledge. In this section, we will consider some extensions that have been proposed that appear to preserve tractability.

## 16.5.1 Sets of Literals

First, let us consider in the propositional case a KB as any finite set of literals, not necessarily complete (that is, with no CWA built in). Because such a knowledge base does not use disjunction explicitly, we might think it would be easier to reason with. It is not, however. 6 Notice that if this KB happens to be the empty set of literals, it will entail an α if and only if α is a tautology. So a good algorithm for reasoning from a set of literals would imply a good algorithm for testing for tautologies, an unlikely prospect.

However, let us now assume that the α in question is small in comparison with an exponentially larger KB. For example, imagine a query that uses at most 20 atoms, whereas the KB might use millions. In this case, here is what we can do: First, we can put α into CNF to obtain a set of clauses c 1, c 2, . . . , cn . Next, we discard tautologous clauses (containing an atom and its negation). It is then the case that KB | = α if and only if KB | = ci for every remaining ci (and if there are no remaining ones, then α was a tautology). Finally, we have this property: 7

<!-- formula-not-decoded -->

6 In fact, the presence of disjunctions is neither necessary nor sufficient for intractability.

7 The argument is this: If the intersection of KB and c i is not empty, then clearly KB | = c i ; if it is empty, we can find an interpretation that makes KB true and makes c i false, and so KB /negationslash| = c i .

So under these conditions we do get tractable reasoning even in the absence of complete knowledge. However, this is for a propositional language; it is far from clear how to extend this idea to an α with quantifiers.

## 16.5.2 Incorporating Definitions

As a second extension, imagine that we have a vivid KB as before. Now assume that we add to it a sentence of the form ∀/vector x . P ( /vector x ) ≡ α , where α is any formula that uses the predicates in the KB and P is a new predicate that does not appear in the KB. For example, we might have a vivid KB that uses the predicate Parent and Female , and we could add a sentence like

<!-- formula-not-decoded -->

Such a sentence serves essentially to define the new predicate in terms of the old ones.

We can still reason efficiently with a vivid KB that has been extended with definitions in this way: If we have a query that contains an atom like P ( t 1, . . . , tn ) where P is one of the defined predicates, we can simply replace it in the query by α ( t 1, . . . , tn ), and continue as before. Note that this formula α can contain arbitrary logical operations (including disjunctions and existential quantifications), because they will end up being part of the query, not of the KB. Furthermore, it is not too hard to see that we could allow recursive definitions like

<!-- formula-not-decoded -->

provided that we were careful about how the expansion would take place. In this case, it would be undecidable whether a sentence was entailed, but arguably, this would be a very modest and manageable form of undecidability.

This idea of a vivid KB together with definitions of unrestricted logical form has a clear connection with PROLOG. A good case can be made that in fact this, rather than Horn clauses, is the proper way to understand PROLOG from a knowledge representation point of view.

## 16.5.3 Hybrid Reasoning

Having seen various forms of limited, special-purpose reasoning algorithms, we might pose the natural question as to whether these can be combined in a single system. What we would like is a system that can use efficient procedures such as equation solvers or subsumption checkers as appropriate, but can also do general first-order reasoning (like reasoning by cases) in those perhaps rare situations where it is necessary to

do so. We might have, for example, a Resolution-based reasoning system where we attempt, as much as possible, to use special-purpose reasoning procedures whenever we can, as part of the derivation process.

One proposal in this direction is what is called semantic attachment . The idea here is that procedures can be attached to certain function and predicate symbols. For example, in the domain of numbers, we might attach the obvious procedures to the function times and the predicate LessThan . Then, when we are dealing with a clause that has ground instances of these expressions, we attempt to simplify them before passing them on to Resolution. For example, the literal P ( a , times (5, 3), x ) would simplify to P ( a , 15, x ) using the procedure attached to times . Similarly, a clause of the form [ LessThan ( quotient (36, 6), 5) ∨ c ] would simplify to c itself, once the first literal had simplified to false . Obviously this reasoning could be done without semantic attachment using Resolution and the axioms of arithmetic. However, as we argued, there is much to be gained by using special-purpose procedures.

A more general version of this idea that is not restricted to ground terms is what is called theory resolution . The idea here is to build a background theory into the unification process itself, the way paramodulation encodes a theory of equality. Rather than attaching procedures to functions and predicates, we imagine that the special-purpose reasoner will extend the notion of which literals are considered to be complementary. For example, suppose we have two clauses,

<!-- formula-not-decoded -->

Using a background theory of LessThan , we can inform Resolution that the two literals in question are complementary, exactly as if one had been p and the other had been ¬ p . In this case, we would get the theory resolution resolvent ( c 1 ∨ c 2) in one step, using this special-purpose reasoner.

One nice application of theory resolution is the incorporation of a description logic into Resolution. Suppose that some of the predicates in a Resolution system are the names of concepts defined elsewhere in a description logic system. For example, we might have the two clauses

<!-- formula-not-decoded -->

where no Resolution steps are possible. However, if both Male and Bachelor are defined in a description logic, we can determine that the former subsumes the latter, and so the two literals are indeed complementary. Thus, we infer the clause

<!-- formula-not-decoded -->

by theory resolution. In this case, we are using a description logic procedure to quickly decide if two predicates are complementary, instead of letting Resolution work with meaning postulates, as discussed earlier.

One concern in doing this type of hybrid reasoning is making sure we do not miss any conclusions: We would like to draw exactly the same conclusions we would get if we used the axioms of a background theory. To preserve this form of completeness, it is sometimes necessary to consider literals that are 'almost complementary.' Consider, for example, the two clauses

<!-- formula-not-decoded -->

There are no complementary literals here, even assuming Male and Bachelor have their normal definitions. However, there is a connection between the two literals in the clauses, in that they are contradictory unless the individual in question is married. Thus, we would say that the two clauses should resolve together to produce the clause

<!-- formula-not-decoded -->

where the third literal in the clause is considered to be a residue of the unification. It is a simple matter in description logics to calculate such residues, and it turns out that without them, or without a significantly more complex form of Resolution, completeness would be lost.

## 16.6 BIBLIOGRAPHIC NOTES

For further discussion of expressiveness versus tractability, see [48, 243]. The review of knowledge representation by Levesque [240] examines the entire field from this perspective, arguing that much of the research can be seen as exploring useful points along the expressiveness-tractability spectrum.

In terms of research addressing the tradeoff directly, Cadoli et al. [65] show that nonmonotonic logics lead to more compact representations, but that this may be at the cost of an increase in computational complexity. Schaerf and Cadoli [365] consider approximate reasoning by looking at consequence operations that give up either soundness or completeness, resulting in a decrease in computational complexity. Logics of explicit belief (see the references in Chapter 2) explore similar ideas.

The description logics FL and FL -are discussed by Brachman and Levesque [46]. Nebel [304] considers the computational complexity of description logics more generally. There are many papers analyzing the complexity of subsumption for description logics (see, for example,

[107, 108, 109, 303]). For the expressiveness of description logics, see Kurtonina and de Rijke [228].

The notion of a vivid KB is introduced by Levesque [241] (see also Borgida and Etherington [35] and Wagner [416]). Reasoning with analogues or models is discussed by Glasgow and a number of others in [165]. For a general reference on reasoning as a whole, viewed as the manipulation of mental models, see Johnson-Laird [204].

For a discussion of reasoning in hybrid systems, see Nebel [303]. Theory Resolution is due to Stickel [401]. The incorporation of a description logic into Resolution was achieved in the KRYPTON system [51, 52].
