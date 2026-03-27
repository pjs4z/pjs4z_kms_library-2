# Knowiedge Representation and Reasoning

## EXPRESSING KNOWLEDGE

The stage is now set for a somewhat more detailed exploration of the process of creating a knowledge base. Recall that knowledge involves taking the world to satisfy some property, as expressed by a declarative sentence. A KB will thus comprise a collection of such sentences, and we take the propositions expressed by these sentences to be beliefs of our putative agent.

Much of this book is an exploration of different languages that can be used to represent the knowledge of an agent in symbolic form with different consequences, especially regarding reasoning. As we suggested in Chapter 2, first-order logic, while by no means the only language for representing knowledge, is a convenient choice for getting started with the knowledge representation enterprise.

## 3.1 KNOWLEDGE ENGINEERING

Having outlined the basic principles of knowledge representation and decided on an initial representation language, we might be tempted to dive right in and begin the implementation of a set of programs that could reason over a specific KB of interest. But before doing so, there are key questions about the knowledge of the agent that need to be considered in the abstract. In the same way that a programmer who is thinking ahead would first outline an architecture for his or her planned system, it is essential that we consider the overall architecture of the system we are about to create. We must think ahead to what it is we ultimately want (or want our artificial agent) to compute. We need to make some

commitments to the reasons and times that inference will be necessary in our system's behavior. Finally, we need to stake out what is sometimes called an ontology -the kinds of objects that will be important to the agent, the properties those objects will be thought to have, and the relationships among them-before we can start populating our agent's KB. This general process, which addresses the KB at the knowledge level, is often called knowledge engineering .

This chapter, then, will be an introductory exercise in knowledge engineering, intended to be specific enough to make vivid the import of the previous two chapters. There are any number of example domains that we might use to illustrate how to use a knowledge representation language to build a KB. Here we pick a common and commonsensical world to illustrate the process, with people and places and relationships that are representative of many of the types of domains that AI systems will address. Given the complexity of human relations and the kind of behaviors that regular people have, we can think of this example domain as a 'soap opera' world. Think of a small town in the midst of a number of scandals and contorted relationships. This little world will include people, places, companies, marriages (and divorces), crimes, death, 'hanky-panky,' and, of course, money.

Our task is to create a KB that has appropriate entailments, and the first things we need to consider are what vocabulary to use and what facts to represent.

## 3.2 VOCABULARY

In creating a KB it is a good idea to start with the set of domain-dependent predicates and functions that provide the basis for the statement of facts about the KB's domain. What sorts of objects will there be in our soapopera world?

The most obvious place to start is with the named individuals who are the actors in our human drama. In FOL, these would be represented by constant symbols, like maryJones , johnQSmith , and so on. We might need to allow multiple identifiers that could ultimately be found to refer to the same individual: At some point in the process our system might know about a ' john ' without knowing whether he is johnQSmith or johnPJones , or even the former joannaSmith . Beyond the human players on our stage, we could of course have animals, robots, ghosts, and other sentient entities.

Another class of named individuals would be the legal entities that have their own identities, such as corporations ( faultyInsuranceCompany ), governments ( evilvilleTownCouncil ), and restaurants ( theRackAndRollRestaurant ). Key places also need to be identified: tomsHouse , theAbandonedRailwayCar , norasJacuzzi , and so on. Finally, other important objects need to be scoped out, such as earring35 , butcherknife1 , and laurasMortgage

(note that it is common to use the equivalent of numeric subscripts to distinguish among individuals that do not have uniquely referring names).

After capturing the set of individuals that will be central to the agent's world, it is next essential to circumscribe the basic types of objects that those individuals are. This is usually done with one-place predicates in FOL, such as Person ( x ). Among the types of unary predicates we will want in our current domain we find Man , Woman , Place , Company , Jewelry , Knife , Contract , and so on. If we expect to be reasoning about certain places based on what types of entities they are, such as a restaurant as a place to eat that is importantly different than someone's living room, for example, then object types like Restaurant , Bar , House , and SwimmingPool will be useful.

Another set of one-place predicates that is crucial for our domain representation is the set of attributes that our objects can have. So we need a vocabulary of properties that can hold for individuals, such as Rich , Beautiful , Unscrupulous , Bankrupt , ClosedForRepairs , Bloody , and Foreclosed . The syntax of FOL is limited in that it does not allow us to distinguish between such properties and the object-types we suggested a moment ago, such as Man and Knife . This usually does not present a problem, although if it were important for the system to distinguish between such types, the language could be extended to do so. 1

The next key predicates to consider are n -ary predicates that express relationships (obviously of crucial interest in any soap-opera world). We can start with obvious ones, like MarriedTo and DaughterOf , and related ones like LivesAt and HasCEO . We can then branch out to more esoteric relationships like HairDresserOf , Blackmails , and HadAnAffairWith . Also, we cannot forget relationships of higher arity than 2, as in LoveTriangle , ConspiresWith , and OccursInTimeInterval .

Finally, we need to capture the important functions of the domain. These can take more than one argument, but are most often unary, as in fatherOf , bestFriendOf , and ceoOf . One thing to note is that all functions are taken to be total in FOL. If we want to allow for the possibility of individuals without friends in our domain, we can use a binary BestFriend predicate instead of a unary bestFriendOf function.

## 3.3 BASIC FACTS

Now that we have our basic vocabulary in place, it is appropriate to start representing the simple core facts of our soap-opera world. Such facts are usually represented by atomic sentences and negations of

1 FOL does not distinguish because in our semantic account, as presented in Chapter 2, both sorts of predicates will be interpreted as sets of individuals for which the descriptions hold.

atomic sentences. For example, we can use our type predicates, applied to individuals in the domain, to represent some basic truths: Man(john) , Woman(jane) , Company(faultyInsuranceCompany) , Knife(butcherknife1) . Such type predications would define the basic ontology of this world. 2

Once we have set down the types of each of our objects, we can capture some of the properties of the objects. These properties will be the chief currency in talking about our domain, since we most often want to see what properties (and relationships) are implied by a set of facts or conjectures. In our sample domain, some useful property assertions might be Rich( john) , ¬ HappilyMarried(jim) , WorksFor(jim,fic) , Bloody(butcherknife1) , and ClosedForRepairs(marTDiner) .

Basic facts like these yield what amounts to a simple database. These facts could indeed be stored in relational tables. For example, each type predicate could be a table, with the table's entries being identifiers for all of the known satisfiers of that predicate. Of course, the details of such a storage strategy would be a symbol-level, not a knowledge-level issue.

Another set of simple facts that are useful in domain representation are those dealing with equality. To express the fact that John is the CEO of Faulty Insurance Company, we could use an equality and a one-place function: john = ceoOf(fic) . Similarly, bestFriendOf(jim) = john would capture the fact that John is Jim's best friend. Another use of equalities would be for naming convenience, as when an individual has more than one name, for example, fic = faultyInsuranceCompany .

## 3.4 COMPLEX FACTS

Many of the facts we would like to express about a domain are more complex than can be captured using atomic sentences. Thus we need to use more complex formulas, with quantifiers and other connectives, to express various beliefs about the domain.

In the soap-opera domain, we might want to express the fact that all the rich men in our world love Jane. To do so, we would use universal quantification, ranging over all of the rich individuals in our world, and over all of the men:

∀ y [ Rich ( y ) ∧ Man ( y ) ⊃ Loves ( y , jane ) ] .

Note that 'rich man' here is captured by a conjunction of predicates. Similarly, we might want to express the fact that in this world all the

2 Note, by the way, that suggestive names are not a form of knowledge representation because they do not support logical inference. Just using ' butcherknife1 ' as a symbol does not give the system any substantive information about the object. This is done using predicates, not orthography.

women, with the possible exception of Jane, love John. To do so, we would use a universal ranging over all of the women, and negate an equality to exclude Jane:

<!-- formula-not-decoded -->

Universals are also useful for expressing very general facts, not even involving any known individuals. For example,

<!-- formula-not-decoded -->

expresses the fact that no one who loves someone will blackmail the one he or she loves.

Note that these universal quantifications could each be expressed without quantifiers if all of the individuals in the soap-opera world were enumerated. It would be tedious if the world were at all large, so the universally quantified sentences are handy abbreviations. Further, as new individuals are born or otherwise introduced into our soap-opera world, the universals will cover them as well.

Another type of fact that needs a complex formula to express it is one that expresses incomplete knowledge about our world. For example, if we know that Jane loves one of John or Jim but not which, we would need to use a disjunction to capture that belief:

<!-- formula-not-decoded -->

Similarly, if we knew that someone (an adult) was blackmailing John, but not who it was, we would use an existential quantifier to posit that unknown person:

<!-- formula-not-decoded -->

This kind of fact would be quite prevalent in a soap-opera world story, although one would expect many such unknowns to be resolved over time.

In contrast to the prior use of universals, these cases of incomplete knowledge are not merely abbreviations. We cannot write a more complete version of the information in another form-it just isn't known.

Anotherusefultypeofcomplexstatementaboutoursoap-operadomain is what we might call a closure sentence, used to limit the domain of discourse. So, for example, we could enumerate if necessary all of the lawyers in our world:

<!-- formula-not-decoded -->

In a similar fashion, we could circumscribe the set of all married couples:

∀ x ∀ y [ MarriedTo ( x , y ) ⊃ ( x = ethel ∧ y = fred ) ∨ . . . ] .

It will then follow that any pair of individuals known to be different from those mentioned in the sentence are unmarried. In an even more general way, we can carve out the full set of individuals in the domain of discourse:

```
∀ x [ x = fic ∨ x = jane ∨ x = jim ∨ x = marTDiner ∨ . . . ] .
```

This ensures that a reasoner would not postulate a new, hitherto unknown object in the course of its reasoning.

Finally, it is useful to distinguish formally between all known individuals with a set of sentences like jane /negationslash= john . This would prevent the accidental postulation that two people were the same, for example, in trying to solve a crime.

## 3.5 TERMINOLOGICAL FACTS

The kinds of facts we have represented so far are sufficient to capture the basic circumstances in a domain, and give us grist for the reasoning mill. However, when thinking about domains like the soap-opera world, we would typically also think in terms of relationships among the predicate and function symbols we have exploited. For example, we would consider it quite 'obvious' in this domain that if it were asserted that john were a Man , then we should answer 'no' to the query Woman(john) . Or we would easily accede to the fact that MarriedTo(jr,sueEllen) was true if it were already stated that MarriedTo(sueEllen,jr) was. But there is nothing in our current KB that would actually sanction such inferences. In order to support such common and useful inferences, we need to provide a set of facts about the terminology we are using.

Terminological facts come in many varieties. Here we look at a sample:

- ■ Disjointness: Often two predicates are disjoint, and the assertion of one implies the negation of the other, as in

<!-- formula-not-decoded -->

- ■ Subtypes: There are many predicates that imply a form of specialization, wherein one type is subsumed by another. For example, since a surgeon is a kind of doctor, we would want to capture the subtype relationship:

This way, we should be able to infer the reasonable consequence that anything true of doctors is also true of surgeons (but not vice versa).

- ■ Exhaustiveness: This is the converse of the subtype assertion, where two or more subtypes completely account for a supertype, as in

<!-- formula-not-decoded -->

- ■ Symmetry: As in the case of the MarriedTo predicate, some relationships are symmetric:

<!-- formula-not-decoded -->

- ■ Inverses: Some relationships are the opposite of others:

<!-- formula-not-decoded -->

- ■ Type restrictions: Part of the meaning of some predicates is the fact that their arguments must be of certain types. For example, we might want to capture the fact that the definition of marriage entails that the partners are persons:
- ■ Full definitions: In some cases, we want to create compound predicates that are completely defined by a logical combination of other predicates. We can use a biconditional to capture such definitions:

```
∀ x , y [ MarriedTo ( x , y ) ⊃ Person ( x ) ∧ Person ( y ) ]
```

<!-- formula-not-decoded -->

As can be seen from these examples, terminological facts are typically captured in a logical language as universally quantified conditionals or biconditionals.

## 3.6 ENTAILMENTS

Nowthat we have captured the basic structure of our soap-opera domain, it is time to turn to the reason that we have done this representation in the first place: deriving implicit conclusions from our explicitly represented KB. Here we briefly explore this notion in an intuitive fashion. This will give us a feel for the consequences of a particular characterization

of a domain. In Chapter 4 we will consider how entailments can be computed in a more mechanical way.

Let us consider all of the basic and complex facts proposed so far in this chapter to be a knowledge base, called KB. Besides asking simple questions of KB like, 'Is John married to Jane?' we will want to explore more complex and important ones, such as, 'Is there a company whose CEO loves Jane?' Such a question would look like this in FOL:

∃ x [ Company ( x ) ∧ Loves ( ceoOf ( x ), jane ) ] ?

What we want to do is find out if the truth of this sentence is implicit in what we already know. In other words, we want to see if the sentence is entailed by KB.

To answer the question, we need to determine whether every logical interpretation that satisfies KB also satisfies the sentence. So let us imagine an interpretation /Ifractur , and suppose that /Ifractur | = KB. It follows then that /Ifractur satisfies Rich ( john ), Man ( john ), and ∀ y [ Rich ( y ) ∧ Man ( y ) ⊃ Loves ( y , jane ) ] , since these are all in KB. As a result, /Ifractur | = Loves(john,jane) . Now since ( john = ceoOf ( fic )) is also in KB, we can conclude that

/Ifractur | = Loves ( ceoOf ( fic ), jane ).

Finally, since and

fic = faultyInsuranceCompany are both in KB, it is the case that

/Ifractur | = Company ( fic ) ∧ Loves ( ceoOf ( fic ), jane ), from which it follows that

/Ifractur | = ∃ x [ Company ( x ) ∧ Loves ( ceoOf ( x ), jane ) ] .

Since this argument goes through for any interpretation /Ifractur , we know that the sentence is indeed entailed by KB.

Observe that by looking at the argument we have made, we can determine not only that there is a company whose CEO loves Jane, but also what that company is. In many applications we will be interested in finding out not only whether something is true or not, but also which individuals satisfy a property of interest. In other words, we need answers not

Company ( faultyInsuranceCompany )

only to yes-no questions, but to wh -questions as well (who? what? where? when? how? why?). 3

Let us consider a second example, which involves a hypothetical. Consider the question, 'If no man is blackmailing John, then is he being blackmailed by someone he loves?' In logical terms, this question would be formulated this way:

∀ x [ Man ( x ) ⊃ ¬ Blackmails ( x , john ) ] ⊃ ∃ y [ Loves ( john , y ) ∧ Blackmails ( y , john ) ] ?

Again, we need to determine whether or not the sentence is entailed by KB. Here we use the easily verified fact that KB | = ( α ⊃ β ) if and only if KB ∪ { α } | = β . So let us imagine that we have an interpretation /Ifractur such that /Ifractur | = KB, and that

/Ifractur | = ∀ x [ Man ( x ) ⊃ ¬ Blackmails ( x , john ) ] .

We must show that

/Ifractur | = ∃ y [ Loves ( john , y ) ∧ Blackmails ( y , john ) ] .

To get to this conclusion, there are a number of steps. First of all, we know that someone is blackmailing John,

/Ifractur | = ∃ x [ Adult ( x ) ∧ Blackmails ( x , john ) ] , since this fact is in KB. Also, KB contains the fact that adults are either men or women,

/Ifractur | = ∀ x [ Adult ( x ) ⊃ ( Man ( x ) ∨ Woman ( x )) ] , and since by hypothesis no man is blackmailing John, we conclude that a woman is blackmailing him:

/Ifractur | = ∃ x [ Woman ( x ) ∧ Blackmails ( x , john ) ] .

Next, as seen in the previous example, we know that

/Ifractur | = Loves(john,jane) .

3 In Chapter 4 we will propose a general mechanism for extracting answers from existential questions.

So, some woman is blackmailing John and John loves Jane. Could she be the blackmailer? Recall that all the women except possibly Jane love John,

/Ifractur | = ∀ y [ Woman ( y ) ∧ y /negationslash= jane ⊃ Loves ( y , john ) ] , and that no one who loves someone will blackmail them,

/Ifractur | = ∀ x ∀ y [ Loves ( x , y ) ⊃ ¬ Blackmails ( x , y ) ] .

We can put these two conditionals together and conclude that no woman other than Jane is blackmailing John:

/Ifractur | = ∀ y [ Woman ( y ) ∧ y /negationslash= jane ⊃ ¬ Blackmails ( y , john ) ] .

Since we know that a woman is in fact blackmailing John, we are forced to conclude that it is Jane:

/Ifractur | = Blackmails ( jane , john ).

Thus, in the end, we have concluded that John loves Jane and she is blackmailing him,

/Ifractur | = [ Loves ( john , jane ) ∧ Blackmails ( jane , john ) ] , and so

/Ifractur | = ∃ y [ Loves ( john , y ) ∧ Blackmails ( y , john ) ] , as desired.

Here we have illustrated in intuitive form how a proof can be thought of as a sequence of FOL sentences, starting with those known to be true in the KB (or surmised as part of the assumptions dictated by the query), that proceeds logically using other facts in the KB and the rules of logic until a suitable conclusion is reached. In Chapter 4 we will examine a different style of proof based on negating the desired conclusion and showing that this leads to a contradiction.

To conclude this section, let us consider what is involved with an entailment question when the answer is no . In the previous example, we made the assumption that no man was blackmailing John. Now let us consider if this was necessary: Is it already implicit in what we have in the KB that someone John loves is blackmailing him? In other words, we wish to determine whether or not KB entails

∃ y [ Loves ( john , y ) ∧ Blackmails ( y , john ) ] .

To show that it does not , we must show an interpretation that satisfies KB but falsifies this sentence. That is, we must produce a specific interpretation /Ifractur = 〈 D , I 〉 and argue that it satisfies every sentence in the KB as well as the negation of the sentence. For the number of sentences we have in KB this is a big job, since all of them must be verified, but the essence of the argument is that without contradicting anything already in KB, we can arrange /Ifractur in such a way that John only loves women, there is only one person in D who is blackmailing John, and it is a man. Thus it is not already implicit in KB that someone John loves is blackmailing him.

## 3.7 ABSTRACT INDIVIDUALS

The FOL language gives us the basic tools for representing facts in a domain, but in many cases there is a great deal of flexibility that can be exercised in mapping objects in that domain onto predicates and functions. There is also considerable flexibility in what we consider to be the individuals in the domain. In this section we will see that it is sometimes useful to introduce new abstract individuals that might not have been considered in a first analysis. This idea of making up new individuals is called reification and is typical, as we shall see in later chapters, of systems like description logics and frame languages.

To see why reification might be useful, consider how we might say that John purchased a bike:

Purchases(john,bike) vs.

Purchases(john,sears,bike) vs.

Purchases(john,sears,bike,feb14) vs.

Purchases(john,sears,bike,feb14,$200) vs. . . .

The problem here is that it seems that the arity of the Purchases predicate depends on how much detail we will want to express, which we may not be able to predict in advance.

A better approach is to take the purchase itself to be an abstract individual; call it p23 . To describe this purchase at any level of detail we find appropriate, we need only use 1-place predicates and functions:

Purchase ( p23 ) ∧ agent ( p23 ) = john ∧ object ( p23 ) = bike

∧ source ( p23 ) = sears ∧ amount ( p23 ) = $200 ∧ . . .

For less detail, we simply leave out some of the conjuncts; for more, we include others. The big advantage is that the arity of the predicate and function symbols involved can be determined in advance.

In a similar way we can capture in a reasonable fashion complex relationships of the sort that are common in our soap-opera world. For example, we might initially consider representing marriage relationships this way:

MarriedTo ( x , y ), but we might also need to consider

PreviouslyMarriedTo ( x , y )

and

ReMarriedTo ( x , y ).

Rather than create a potentially endless supply of marriage and remarriage (and divorce and annulment and so on) predicates, we can reify marriage and divorce events as abstract individuals and determine anyone's current marital status and complete marital history directly from them:

<!-- formula-not-decoded -->

It is now possible to define these predicates ( PreviouslyMarriedTo , etc.) in terms of the existence (and chronological order) of appropriate marriage and divorce events.

In representing commonsense information like this we also find that we need individuals for numbers, dates, times, addresses, and so on. Basically, any 'object' about which we can ask a whquestion should have an individual standing for it in the KB so it can be returned as the result of a query.

The idea of reifying abstract individuals leads to some interesting choices concerning the representation of quantities . For example, an obvious representation for a person's age would be something like this:

<!-- formula-not-decoded -->

If a finer-grained notion of age is needed in an application, we might prefer to represent a person's age in months (this is particularly common when talking about young children):

<!-- formula-not-decoded -->

4 For some purposes a more qualitative view of age might be in order, as in age(suzy) = teenager or age(suzy) = minor .

Of course, there is a relationship between ageInYears and ageInMonths . However, we have exactly the same relationship between quantities like durationInYears and durationInMonths , and between expectedLifeInYears and expectedLifeInMonths .

To capture all these regularities, it might be better to introduce an abstract individual to stand for a time duration, independent of any units. So we might take age ( suzy ) to denote an abstract quantity of time quite apart from Suzy and 14, and assert that

<!-- formula-not-decoded -->

as a way of saying what this quantity would be if measured in years. Now we can write very general facts about such quantities such as

<!-- formula-not-decoded -->

to relate the two units of measurement. Similarly, we would have centimeters ( x ) = 100 ∗ meters ( x ).

We could continue in this vein with locations and times. For example, instead of time ( m17 ) = 'Jan 5 1992 4:47:03EST'

where we are forced to decide on a fixed granularity, we could use time ( m17 ) = t41 ∧ year ( t41 ) = 1992 ∧ month ( t41 ) = Jan ∧ . . .

where we have reified time points. This type of representation of abstract individuals for quantities, times, locations, and so on is a common technique similar to the reification of events illustrated earlier.

## 3.8 OTHER SORTS OF FACTS

With the apparatus described so far we have seen how to represent the basic facts and individuals of a commonsense domain like our soap-opera world. Before moving on to a look at the variations in different knowledge representation systems and their associated inference machinery, it is important to point out that there are a number of other types of facts about domains that we may want to capture. Each of these is problematical for a straightforward application of first-order logic, but as we shall see in the remainder of the book, they may be represented with extensions of FOL or with other knowledge representation languages. The choice of the language to use in a system or analysis will ultimately depend on what types of facts and conclusions are most important for the application.

Among the many types of facts in the soap-opera world that we have not captured are the following:

- ■ statistical and probabilistic facts: These include those that involve portions of the sets of individuals satisfying a predicate, in some cases exact subsets and in other cases less exactly quantifiable:
- -Half of the companies are located on the East Side.
- -Most of the employees are restless.
- -Almost none of the employees are completely trustworthy.
- ■ default and prototypical facts: These cite characteristics that are usually true, or reasonable to assume true unless told otherwise:
- -Company presidents typically have secretaries intercepting their phone calls.
- -Cars have four wheels.
- -Companies generally do not allow employees that work together to be married.
- -Birds fly.
- ■ intentional facts: These express people's mental attitudes and intentions, that is, they can reflect the reality of people's beliefs but not necessarily the 'real' world itself:
- -John believes that Henry is trying to blackmail him.
- -Jane does not want Jim to know that she loves him.
- -Tom wants Frank to believe that the shot came from the grassy knoll.

This is not the end of what we would like to be able to express in a KB, of course. In later chapters we will want to talk about the effects of actions and will end up reifying both actions and states of the world. Ultimately, a knowledge-based system should be able to express and reason with anything that can be expressed by a sentence of English, indeed, anything that we can imagine as being either true or false. Here we have only looked at simple forms that are easily expressible in FOL. In subsequent chapters we will examine other representation languages with different strengths and weaknesses. First, however, we turn to how we might compute entailments of a KB in FOL.

## 3.9 BIBLIOGRAPHIC NOTES

The catalogue of concepts (constants, relations, functions, etc.) used to represent knowledge about a problem domain has come to be called an ontology [1, 85, 171]. A very substantial, many-year attempt to

develop a universal ontology for commonsense reasoning has been the CYC project [235]. Among some smaller projects with related ambitions is the KM project [71, 72].

A number of standards have been proposed for communicating knowledge between knowledge-based systems and for representing knowledge in a standard format. These include the Knowledge Interchange Format KIF [151, 152] (for a critique of KIF, see Ginsberg [159]), the Knowledge Query Manipulation Language KQML [229, 230], the DARPA Agent Markup Language DAML [185], the Ontology Inference Layer OIL [126], and the Web Ontology Language OWL [286]. Some of this work is making its way into the broader world of the World Wide Web via what is called the 'Semantic Web' [27].

The domain closure assumption and unique names assumption were introduced by Reiter [341] and will be examined in detail in Chapter 11. As noted in Chapter 2, the formal truth-valued semantics for first-order logic is largely credited to Tarski [405], although it follows on from earlier work. For further discussion, see Etchemendy [121].
