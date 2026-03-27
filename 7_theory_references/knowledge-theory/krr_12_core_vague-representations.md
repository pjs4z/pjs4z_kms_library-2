# Knowiedge Representation and Reasoning

## VAGUENESS, UNCERTAINTY, AND DEGREES OF BELIEF

In earlier chapters, we learned how precise logical statements about the world, in many different forms, can be useful for capturing knowledge and applying it. However, when we try to emulate the more commonsensical kinds of reasoning that people do, we find that the crisp precision of classical logics may fall short of what we want. As we saw in Chapter 11, trying to represent what is known about a typical bird stretches our logical forms in one direction-not every bird has all of what we usually think of as the characteristics of birds in general. But there are additional needs in Artificial Intelligence that ask us to extend our representations in other ways.

Sometimes it is not appropriate to express a general statement with the totality of a logical universal. In other words, not every generality has the force of ' P s are always, purely, exactly, and unarguably Q s.' As we have seen, there are circumstances where P s might usually (or perhaps only rarely ) be Q s; for example, birds usually fly, but not always. In other cases, P s might be fair, but not excellent examples of Q s; we might, for example, prefer to say that someone is barely competent, or somewhat tall. In situations where we use physical sensors, we might also have some unavoidable imprecision, as with, for example, a thermometer that is only accurate to a certain precision.

These cases show that in many situations it may be hard to gauge something precisely or categorically. In addition to the intrinsic imperfection of statements like those just mentioned, the way that we generate conclusions from data may also be imprecise. For example, if we learn a fact or a rule from some other person, we may need to discount for that

person's untrustworthiness, fallibility, or past inaccuracies. Similarly, we may only understand a physical system to a modest level of depth, and not be able to confidently apply rules in 100% of the cases; such is the case with many types of medical knowledge.

In cases like these, the use of equivocal information and imperfect rules can yield conclusions that 'follow' from premises, but not in the standard logical sense we have been investigating so far. The 'conclusions' that we come to may not be categorical: We may not be confident in an answer, or only be able to come within some error range of the true answer, or only really be able to say that something is 'pretty good.' As a result of this fairly common need to equivocate on specific data and general rules, we need to find ways to stretch the types of knowledge representation techniques we have investigated so far in this book. In this chapter, we look at some of the more common ways to expand our core representations to include frequencies, impurity of examples, doubt, and other modes of noncategorical description.

## 12.1 NONCATEGORICAL REASONING

A natural first reaction to the need to expand our interpretation of what follows from some premises would be to suggest using probabilities . A probability is a number expressing the chance that a proposition will be true or that an event will occur. The introduction of numbers-especially real numbers-wouldseemtobethekeytoavoidingthecategoricalnature of binary logical values. Given the introduction of the notion of 'less than 100%' into the knowledge representation mix, we can easily see a way to go from 'all birds fly' to '95% of birds fly.'

But as appealing as probabilities are, they won't fit the bill in all ways. Certainly there will be repeatable sequences of events for which we will want to represent the likelihood of the next outcome-probabilities work well for sequences like coin tosses-but we also need to capture other senses of 'less than 100%.' For example, when we talk about the chances that the Blue Jays will win the World Series, or that Tweety will fly, we are not talking really about the laws of chance (as we would in assessing the probability of 'heads' in tossing a fair coin), but rather about the development of opinions based on evidence and an inference about the possibility of the occurrence of an individual event or the property of a specific bird. Finally, in a somewhat different vein, to speak of someone being 'fairly tall' doesn't feel like the use of a probability at all.

So let us take a moment to sort out some different ways to loosen the categorical grip of standard logics. We start by looking at a typical logical sentence of the form ∀ xP ( x ), as in 'Everyone in this room is married,' or 'Everyone in my class is tall.' We can distinguish at least

three different types of modification we might try in order to make this logical structure more flexible:

1. We can relax the strength of the quantifier . Instead of 'for all x ,' we might want to say 'for most x ' or 'for 95% of x ,' as in '95% of the people in this room are married.' This yields an assertion about frequency-a statistical interpretation. We say that our use of probability in such sentences is objective , because it is about the world, pure and simple, and not subject to interpretation or degrees of confidence.
2. Wecouldrelaxtheapplicability of the predicate . Instead of only strict assertions like 'Everyone in my class is (absolutely) tall,' we could have statements like 'Everyone in my class is moderately tall.' This yields the notion of a predicate like 'tall' that applies to an individual to a greater or lesser extent. We call these vague predicates . Note that with the relaxation of the predicate, a person might be considered simultaneously to be both tall (strongly) and short (weakly).
3. Wecouldrelaxourdegreeofbeliefinthe sentence as a whole. Instead of saying, 'Everyone in the room is married,' we might say, 'I believe that everyone in the room is married, but I am not very sure.' This lack of confidence can come from many sources, but it does not reflect a probabilistic concern (either everyone is married or they're not) or a less-than-categorical predicate (a person is either fully married or not married at all). Here we are dealing with uncertain knowledge ; when we can quantify our lack of certainty, we are using a notion of subjective probability, because it reflects some individual's personal degree of belief, and not the objective frequency of an event.

Wenowlookatobjective probabilities, subjective probabilities, and vague predicates, in turn. This separation of concerns allows us to better determine appropriate representational mechanisms for less-than-categorical statements. However, nothing says that these three representational approaches cannot work together: We may need to represent statements like 'I am pretty sure that most of the people in the room are fairly short.' Also, many of the concepts we introduce (like the basic postulates of probability) will connect all three approaches.

## 12.2 OBJECTIVE PROBABILITY

Objective probabilities are about frequency . Even though we like to talk in terms of the probability or chance of a single event happening, for

example, whether the next card I am dealt will be the ace of spades, or whether tomorrow will be rainy, the 'chance of rain' we speak of actually refers to the percentage of time that a rain event will happen in the long run , when the conditions are exactly the same as they are now. In frequentist terms, the 'chance of x ' is really the percentage of times x is expected to happen out of a sequence of many events, when the basic process is repeated over and over, each event is independent of those that have gone before, and the conditions each time are exactly the same. As a result, the notion of objective probability, or chance of something, is best applied to processes like coin flipping and card drawing. Weather forecasting draws on the fact that the conditions today are similar enough to the conditions on prior days to help us decide how to place our bets-whether or not to carry an umbrella or go ahead with a planned picnic.

The kind of probability that deals with factual frequencies is called objective because it does not depend on who is assessing the probability. (In Section 12.3, we will talk about subjective probabilities, which deal with degrees of belief.) Because this is a statistical view, it does not directly support the assignment of a belief about a random event that is not part of any obvious repeatable sequence.

## 12.2.1 The Basic Postulates

Technically, a probability is a number between 0 and 1 (inclusive) representing the frequency of an event (e.g., a coin's landing on 'heads' two times in a row) in a large enough space of random samples (e.g., a long sequence of coin flips). An event with probability 1 is considered to always happen, and one with probability 0 to never happen. More formally, we begin with a universal set U of all possible occurrences, for example, the result of a large set of coin flips. An event a is understood to be any subset of U . A probability measure Pr is a function from events to numbers in the interval [ 0, 1 ] satisfying the following two basic postulates:

1. Pr ( U ) = 1.
2. If a . . . ,

<!-- formula-not-decoded -->

It follows immediately from these two postulates that

<!-- formula-not-decoded -->

and hence that

<!-- formula-not-decoded -->

It also follows (less obviously) from these that for any two events a and b ,

<!-- formula-not-decoded -->

Another useful consequence is the following:

If b 1, b 2, . . . , bn are disjoint events and exhaust all the possibilities, that is, if ( bi ∩ bj ) = {} for i /negationslash= j , and ( b 1 ∪ · · · ∪ bn ) = U , then

<!-- formula-not-decoded -->

When thinking about probability, it is sometimes helpful to think in terms of a very simple interpretation of Pr : We imagine that U is a finite set of some sort and that Pr ( a ) is the number of elements in a divided by the size of U , in other words, the proportion of elements of U that are also in a . It is easy to confirm that this particular set-theoretic interpretation of Pr satisfies the two basic postulates stated earlier, and hence all the other properties as well.

## 12.2.2 Conditional Probability and Independence

A key idea in probability theory is conditioning . The probability of one event may depend on its interaction with others. We write a conditional probability with a vertical bar (' | ') between the event in question and the conditioning event; for example, Pr ( a | b ) means the probability of a , given that b has occurred. In terms of our simple finite set interpretation, whereas Pr ( a ) means the proportion of elements that are in a among all the elements of U , Pr ( a | b ) means the proportion of elements that are in a among the elements of b . This is defined more formally by the following: 1

<!-- formula-not-decoded -->

Note that we cannot predict in general the value of Pr ( a ∩ b ) given the values of Pr ( a ) and Pr ( b ). In other words, in terms of our simple settheoretic interpretation, we cannot predict the size of ( a ∩ b ) given only the sizes of a and b .

It does follow immediately from the definition of conditioning that

<!-- formula-not-decoded -->

1 This conditional probability is considered to be undefined if b has zero probability.

and more generally, we have the following chain rule :

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

We also get conditional versions of the properties noted earlier, such as

<!-- formula-not-decoded -->

and the following:

If b 1, b 2, . . . , bn are disjoint events and exhaust all the possibilities, then

<!-- formula-not-decoded -->

A very useful rule, called Bayes' rule , uses the definition of conditional probability to relate the probability of a given b to the probability of b given a :

<!-- formula-not-decoded -->

Imagine, for example, that a is a disease and b is a symptom, and we wish to know the probability of someone having the disease given that they exhibit the symptom. Although it may be hard to estimate directly the frequency with which the symptom indicates the disease, it may be much easier to provide the numbers on the right-hand side of the equation, that is, the unconditional (or a priori) probabilities of the disease and of the symptom in the general population, and the probability that the symptom will appear given that the disease is present. We will find Bayes' rule especially helpful when we consider subjective probabilities.

Finally, we say that an event a is conditionally independent of event b if b does not affect the probability of a , that is, if

<!-- formula-not-decoded -->

This says that the chance of getting event a is unaffected by whether or not event b has occurred. In terms of our simple set-theoretic interpretation, a is conditionally independent of b if the proportion of a elements within set b is the same as the proportion of a elements in the general population U . It follows from the definition that event a is independent of b if and only if

<!-- formula-not-decoded -->

if and only if b is independent of a . So the relation of conditional independence is symmetric. We also say that a and b are conditionally independent given c if

## Pr ( a | b ∩ c ) = Pr ( a | c ).

Observe that when we are trying to assess the likelihood of some event a given everything we know, it will not be sufficient to know only some of the conditional probabilities regarding a . For example, it does not help to know the value of Pr ( a | c ) when we want to calculate Pr ( a | b ∩ c ), because the probability of a given both b and c is unrelated to the probability of a given just c , unless a is known to be independent from b given c .

## 12.3 SUBJECTIVE PROBABILITY

As proposed in Section 12.1, an agent's subjective degree of confidence or certainty in a sentence is separable from and indeed orthogonal to the propositional content of the sentence itself. Regardless of how vague or categorical a sentence may be, the degree of belief in it can vary. We might be absolutely certain, for example, that Bill is quite tall; similarly, we might only suspect that Bill is married.

Degrees of beliefs of this sort are often derived from observations about groups of things in the world. We may be confident that it will rain today because of the statistical observation about similar-looking days in the past. Moving from statistics to graded beliefs about individuals thus seems similar to the move we make from general facts about the world to defaults. We may conclude that Tweety the bird flies based on a belief that birds generally fly, but default conclusions tend to be all or nothing: We conclude that Tweety flies or we do not. With subjective beliefs, we are expressing levels of confidence rather than all-or-nothing conclusions.

Because degrees of belief often derive from statistical considerations, they are usually referred to as subjective probabilities . Subjective probabilities and their computations work mechanically like objective ones, but are used in a different way. We work with them typically in seeing how evidence combines to change our confidence in a belief about the world, rather than to simply derive new conclusions.

In the world of subjective probability, we define two types of probability relative to drawing a conclusion. The prior probability of a sentence α involves the prior state of information or background knowledge (which we indicate by β ): Pr ( α | β ). For example, suppose we know that .2% of the general population has hepatitis. Given just this, our degree of belief that some randomly chosen individual, John, has hepatitis is .002. This would be the subjective probability prior to any specific evidence to consider about John. A posterior probability is derived when new evidence

is taken into account: Pr ( α | β ∧ γ ), where γ is the new evidence. If we take into account evidence that John is jaundiced, for example, we may conclude that the posterior probability of John's having hepatitis, given his symptoms and the prior probability, is .65. A key issue then, is how we combine evidence from various sources to reevaluate our beliefs.

## 12.3.1 From Statistics to Belief

As we have pointed out, there is a basic difference between statistical information like 'the probability that an adult male is married is .43' and a graded belief about whether a particular individual is married. Intuitively, it ought to be reasonable to try to derive beliefs from statistical information. The traditional approach to doing this is to find a reference class for which we have statistical information, and use the statistics about the class to compute an appropriate degree of belief for the individual. A reference class would be a general class into which the individual in question would fit and information about which would comfortably seem to apply.

For example, imagine trying to assign a degree of belief to the proposition 'Eric is tall,' where Eric is an American male. If all we knew was this,

## A 20% of American males are tall,

we might be inclined to assign a value of .2 to our belief about Eric's height. This move from statistics to belief is usually referred to as direct inference .

But there is a problem with such a simpleminded technique. Individuals will in general belong to many classes. For example, we might know that Eric is from California, and that

## B 32% of Californian males are tall.

In general, more specific reference classes would seem to be more informative. So we should now be inclined to assign a higher degree of belief to 'Eric is tall,' because (B) gives us more specific information. But suppose we also know that

## C 1% of jockeys are tall.

If we do not know Eric's occupation, should we leave our degree of belief unchanged? Or do we have to estimate the probability of his also being a jockey before we can decide? Imagine we also know that

## D 8% of American males ride horses,

and

## E Eric collects unusual hats.

Does this change anything, or is it irrelevant? Simple direct inference computations are full of problems because of multiple reference classes. This is reminiscent of our description of specificity in inheritance networks and the problems with simple algorithms like shortest path.

## 12.3.2 A Basic Bayesian Approach

Given problems like these, it would be nice to have a more principled way of calculating subjective probabilities and how these are affected by new evidence.

As a starting point, we might assume that we have a number of propositional variables (or atomic sentences) of interest, p 1, . . . , pn . For example, p 1 might be the proposition that Eric is a lawyer, p 2 might be the proposition that Sue is married, p 3 might be the proposition that Linda is rich, and so on. In different states of the world, different combinations of these sentences will be true. We can think of each state of the world as characterized by an interpretation I that specifies which atomic sentences are true and which are false. By a joint probability distribution J we mean a specification of the degree of belief for each of the 2 n truth assignments to the propositional variables. In other words, for each interpretation I , J ( I ) is a number between 0 and 1 such that ∑ J ( I ) = 1, where the sum is over all 2 n possibilities. Intuitively, we are imagining a scenario where an agent does not know the true state of the world and J ( I ) is the degree of belief the agent assigns to the world state specified by I .

Using a joint probability like this, we can calculate the degree of belief in any sentence involving any subset of the variables. The idea is that the degree of belief in α is the sum of J over all interpretations where α is true. In other words, we believe α to the extent that we believe in the world states that satisfy α . More formally, we define

<!-- formula-not-decoded -->

and where, as before, Pr ( α | β ) = Pr ( α ∧ β ) ÷ Pr ( β ). By this account, the degree of belief that Eric is tall given that he is male and from California is the sum of J over all possible world states where Eric is tall, male, and fromCalifornia divided by the sum of J over all possible world states where Eric is male and from California. It is not hard to see that this definition of subjective probability satisfies the two basic postulates of probability listed in Section 12.2.

While this approach does the right thing, and tells us how to calculate any subjective probability given any evidence, there is one major problem with it: It assumes we have a joint probability distribution over all of the variables we care about. For n atomic sentences, we would need to

specify the values of 2 n -1 numbers. 2 This is unworkable for any practical application.

## 12.3.3 Belief Networks

In order to cut down on what needs to be known to reason about subjective probabilities, we will need to make some simplifying assumptions.

First, we introduce some notation. Assuming we start with atomic sentences p 1, . . . , pn , we can specify an interpretation using 〈 P 1, . . . , Pn 〉 , where each uppercase Pi is either pi (when the sentence is true) or ¬ pi (when the sentence is false). From our definition, we see that

<!-- formula-not-decoded -->

because there is a single interpretation that satisfies the conjunction of the literals.

One extreme simplification we could make is to assume that all of the atomic sentences are conditionally independent from each other. This amounts to assuming that

<!-- formula-not-decoded -->

With this assumption, we would only need to know n numbers to fully specify the joint probability distribution, and therefore all other probabilities. But this independence assumption is too extreme. Typically there will be dependencies among the atomic sentences.

Here is a better idea: Let us first of all represent all the variables pi in a directed acyclic graph, which we will call a belief network (or Bayesian network). Intuitively, there should be an arc from pi to pj if we think of the truth of the former as directly affecting the truth of the latter. (We will see an example later.) We say in this case that pi is a parent of pj in the belief network.

Let us suppose that we have numbered the variables in such a way that the parents of any variable pj appear earlier in the ordering than pj . We can always do this, because the graph is acyclic. Observe that by the chain rule of Section 12.2, it is the case that

<!-- formula-not-decoded -->

2 This is one less than 2 n because we can use the constraint that the sum of all J values equals 1.

We can see that formulated this way, the joint probability distribution still needs 2 n -1 numbers, because for each term Pr ( Pj + 1 | P 1 ∧ · · · ∧ Pj ) there are 2 j conditional probabilities to specify (corresponding to the truth or falsity of p 1, . . . , pj ), and ∑ 2 j = 2 n -1. However, what we are willing to assume in a belief network is this:

Each propositional variable in the belief network is conditionally independent from the nonparent variables given the parent variables.

More precisely, we assume that

<!-- formula-not-decoded -->

where parents ( Pj + 1) is the conjunction of those P 1, . . . , Pj literals that are parents of pj + 1 in the graph. With these independence assumptions, it follows that

<!-- formula-not-decoded -->

The idea of belief networks, then, is to use this equation to define a joint probability distribution J , from which any probability we care about can be calculated.

Before looking at an example, observe that to fully specify J , we need to know Pr ( P | parents ( P )) for each variable p . If p has k parents in the belief network, we will need to know the 2 k conditional probabilities, corresponding to the truth or falsity possibilities of each parent. Summing up over all variables, we will have no more than n · 2 k numbers to specify, where k is the maximum number of parents for any node. As n grows, we expect this number to be much smaller than 2 n .

Consider the four-node belief network in Figure 12.1. This graph represents the assumption that

<!-- formula-not-decoded -->

We can see that the full joint probability distribution is completely specified by (1 + 2 + 2 + 4) = 9 numbers, rather than the 15 that would be required without the independence assumptions.

## 12.3.4 An Example Network

Let us look at an example to see how we might compute using belief networks. First, we construct the graph: We assign a node to each variable in the domain and draw arrows toward each node p from a select set of nodes perceived to be 'direct causes' of p . Here is a sample problem due

<!-- image -->

A Simple Belief Network

## to Eugene Charniak:

We want to do some reasoning about whether or not my family is out of the house. Imagine the family has a dog. We virtually always put the dog out ( do ) when the family is out ( fo ). We also put the dog out for substantial periods of time when it has a (fortunately, infrequent) bowel problem ( bp ). A reasonable proportion of the time when the dog is out, you can hear her barking ( hb ) when you approach the house. One last fact: we usually (but not always) leave the light on ( lo ) outside the house when the family is out.

Using this set of facts, we can construct the belief network of Figure 12.2, where the arcs can be interpreted as causal connections.

This graph represents the following assumption about the joint probability distribution:

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

This joint distribution is considerably simpler than the full one involving the five variables, given the independence assumptions captured in the belief network. As a result, we need only (1 + 2 + 1 + 4 + 2) = 10 numbers to specify the full probability distribution, as shown in the figure.

Suppose we want to use this belief network with the numbers in the figure to calculate the probability that the family is out, given that the light is on but we don't hear barking: Pr ( fo | lo ∧¬ hb ). Using the definition of conditional probability, this translates to the following:

<!-- formula-not-decoded -->

<!-- image -->

## ■ FIGURE 12.2

A Belief Network Example

The sum in the numerator has four terms, and the sum in the denominator has eight terms (the four from the numerator and four others where FO is false). We can compute the eight needed elements of the joint distribution from the probability numbers given in the figure, as follows:

1. J ( 〈 fo , lo , bp , do , ¬ hb 〉 ) = .15 × .6 × .01 × .99 × .3 = .0002673, that is, Pr ( fo ) · Pr ( lo | fo ) · Pr ( bp ) · Pr ( do | fo ∧ bp ) · (1 -Pr ( hb | do ))
2. J ( 〈 fo , lo , bp , ¬ do , ¬ hb 〉 ) = .15 × .6 × .01 × .01 × .99 = .00000891
3. J ( 〈 fo , lo , ¬ bp , do , ¬ hb 〉 ) = .15 × .6 × .99 × .9 × .3 = .024057
4. J ( 〈 fo , lo , ¬ bp , ¬ do , ¬ hb 〉 ) = .15 × .6 × .99 × .1 × .99 = .0088209
5. J ( 〈¬ fo , lo , bp , do , ¬ hb 〉 ) = .85 × .05 × .01 × .97 × .3 = .000123675
6. J ( 〈¬ fo , lo , bp , ¬ do , ¬ hb 〉 ) = .85 × .05 × .01 × .03 × .99 = .0000126225
7. J ( 〈¬ fo , lo , ¬ bp , do , ¬ hb 〉 ) = .85 × .05 × .99 × .3 × .3 = .00378675
8. J ( 〈¬ fo , lo , ¬ bp , ¬ do , ¬ hb 〉 ) = .85 × .05 × .99 × .7 × .99 = .029157975

Thus, Pr ( fo | lo ∧¬ hb ) is the sum of the first four values from the previous page (.003315411) divided by the sum of all eight values (.00662369075), which is about .5.

It is sometimes possible to compute a probability value without using the full joint distribution. For example, if we wanted to know the probability of the family's being out given just that the light was on, Pr ( fo | lo ), we could first use Bayes' rule to convert Pr ( fo | lo ) to Pr ( lo | fo ) × Pr ( fo ) ÷ Pr ( lo ). From our given probabilities, we know the first two terms, but not the value of Pr ( lo ). But we can compute that quite simply: Pr ( lo ) = Pr ( lo | fo ) × Pr ( fo ) + Pr ( lo |¬ fo ) × Pr ( ¬ fo ). We have each of those four values available (the last one using the rule for negation), and thus we have all the information we need to compute Pr ( fo | lo ) without going through the full joint distribution.

In a sense, using the full joint probability distribution to compute a degree of belief is like using the set of all logical interpretations to compute entailment: It does the right thing, but is feasible only for small problems. While a belief network may make what needs to be known in advance practical, it does not necessarily make reasoning practical. Not surprisingly, calculating a degree of belief from a belief network can be shown to be NP-hard, as hard as full satisfiability. More surprisingly, determining an approximate value for a degree of belief can also be shown to be NP-hard. Nonetheless, specialized reasoning procedures have been developed that appear to work well on certain practical problems or on networks with restricted treelike topologies.

## 12.3.5 Influence Diagrams

Belief networks are useful for computing subjective probabilities based on independence assumptions and causal relationships, but in making decisions under uncertainty, there are usually other factors to take into account, such as the relative merit of the different outcomes and their costs. In general, these are concerns in what is usually called decision theory and lie outside the scope of this book. However, one simple approach to decision making is worth glancing at, because it is based on a direct extension to the belief network representation scheme we have just seen.

Influence diagrams attempt to extend the reasoning power of belief networks with a larger set of node-types. In Figure 12.3, which might allow us to decide what course of action to take in the face of coronary artery disease, we see four types of nodes: Chance nodes are drawn as circles and represent probabilistic variables as before, deterministic nodes are drawn as double circles and represent straightforward computations based on their inputs, decision nodes are drawn as rectangles and represent all-or-nothing decisions to be made by the user, and

<!-- image -->

Influence Diagram the value node -there is only one-is drawn as a diamond and represents the final decision to be made based on some valuation function. Arcs in the diagram represent the appropriate obvious influence or relevance relationships (probabilistic and deterministic) between the nodes.

The intent with diagrams like these is for a system to reason about the relationships between variables that are probabilistically determined, choice determined, and deterministically determined. This yields a powerful framework to support decision making, and a number of implemented systems reason with these sorts of representations.

## 12.3.6 Dempster-Shafer Theory

There are other techniques available for allowing a system to pool evidence and support decisions. Although we will not go into any of these in detail, it is worth mentioning one of the more prominent alternatives, often called Dempster-Shafer theory , after the inventors.

Consider the following example. If we flip an unbiased coin, the degree of belief would be .5 that the coin comes out heads. But now consider flipping a coin where we do not know whether or not the coin is biased. In fact, it may have tails on both sides, for all we know. In cases like this, although we have no reason to prefer heads to tails, we may not want to

assign the same degree of belief of .5 to the proposition that the result is heads. Instead, due to lack of information, we may want to say only that the degree of belief lies somewhere between 0 and 1.

Instead of using a single number to represent a degree of belief, Dempster-Shafer representations use two-part measures, called belief and plausibility . These are essentially lower and upper bounds on the probability of a proposition. For a coin known to be perfectly unbiased, we have .5 belief and .5 plausibility that the result is heads; but for the mystery coin, we have 0 belief that the result is heads (meaning we have no reason to give it any credence) and 1 plausibility (meaning we have no reason to disbelieve it either). The 'value' of a propositional variable is represented by a range, which we might call the possibility distribution of the variable.

To see where these ideas are useful, imagine we have a simple database with names of people and their believed ages. In a situation with complete knowledge, the ages would be simple values (e.g., 24). But we might not know the exact age of someone and would instead have the age field in the table filled by a range:

| Name    | Age     |
|---------|---------|
| Mary    | [22,26] |
| Tom     | [20,22] |
| Frank   | [30,35] |
| Rebecca | [20,22] |
| Sue     | [28,30] |

This would mean, for example, that we believed the age of Tom to lie somewherebetween20and22; {20, 21, 22} would be the set of possibilities for age ( tom ).

In this kind of setting, simple membership questions like age ( x ) ∈ Q are no longer applicable. It is more natural to ask about the possibility of Q given the possibility distribution of age ( x ). For example, given the table, if Q = [ 20, 25 ] , it is possible that age ( mary ) ∈ Q , it is not possible that age ( frank ) ∈ Q , and it is certain that age ( rebecca ) ∈ Q .

This calculation seems commensurate with the information provided. In fact, the Dempster-Shafer combination rule (more complex than we

Now consider the following question: What is the probability that the age of an individual selected at random from the table is in the range [ 20, 25 ] ? We would like to say that the belief (lower bound) in this proposition is 2/5, because two of the five people in the table are of necessity in the age range from 20 to 25, and the plausibility (upper bound) in this proposition is 3/5, because at most three of the five people in the table are in the age range. So the answer is the interval [ .4, .6 ] .

can go into here) allows us to combine multiple sources of information like these in which we have varying levels of knowledge and confidence.

## 12.4 VAGUENESS

As mentioned in Section 12.1, quite apart from considerations of frequency and degree of belief, we can consider the degree to which certain predicates are satisfied.

Let us begin with this question: Is a man tall if his height is 5 feet 9 inches? A first answer might be, compared to what? Obviously, the tallness of a man depends on whether we are comparing him to jockeys, to basketball players, or to all North American males. But suppose we fix on a reference class, so that by 'tall' we really mean 'tall compared to the rest of North American males.' We might still want to say that this is not a clear-cut affair; people are tall to a certain degree , just as they are healthy, fast runners, or close to retirement to varying degrees.

Predicates like these that are intuitively thought of as holding to a degree are called vague predicates . In English, these correspond to adjectives that can be modified by the adverb 'very,' unlike, for instance, 'married' or 'dead.' Typically, we assume that for each vague predicate there is a corresponding precise base function in terms of which the predicate is understood. For 'tall' the base function is 'height'; for 'rich' it is 'net worth'; for 'bald' it might be something like 'percentage hair cover.'

We can capture the relationship between a vague predicate like Tall and its base function height using a function like the one depicted in Figure 12.4, which we call a degree curve . As the height of a person

<!-- image -->

■

FIGURE 12.4

A Degree Curve for the Vague Predicate Tall

<!-- image -->

Degree Curves for Variants on Tall

(a North American male) varies from 4 to 8 feet, this curve shows a degree of tallness, from 0 (not at all) to .5 (middling) to 1 (totally). This definition of Tall would yield the following values for various individuals and their heights:

| Individual   | Height   |   Degree of Tallness |
|--------------|----------|----------------------|
| Larry        | 4'6'     |                 0    |
| Roger        | 5'6'     |                 0.25 |
| Henry        | 5'9'     |                 0.5  |
| Michael      | 6'2'     |                 0.9  |
| Wilt         | 7'1'     |                 1    |

Curves for Short , VeryTall , and FairlyTall , which are also based on height , are shown in Figure 12.5. The predicate Short varies in degree in a way that is complementary to Tall ; VeryTall is similar to Tall but rises later; FairlyTall rises earlier but then decreases, reflecting the fact that an individual can be too tall to be considered to be only FairlyTall to a high degree. The individuals in the table would thus have the following degrees of Short ness and VeryTall ness:

| Individual   | Height   |   Degree of Shortness |   Degree of VeryTallness |
|--------------|----------|-----------------------|--------------------------|
| Larry        | 4'6'     |                  1    |                     0    |
| Roger        | 5'6'     |                  0.75 |                     0    |
| Henry        | 5'9'     |                  0.5  |                     0.1  |
| Michael      | 6'2'     |                  0.1  |                     0.47 |
| Wilt         | 7'1'     |                  0    |                     1    |

In a more qualitative way, given these degree curves, we might consider a man who is 5'6' pretty short (.75), and at the same time barely tall (.25). In these figures, we have drawn the degree curves as straight lines with similar slopes, but there is no reason why they cannot be smooth rounded curves or have different slopes. The crucial thing is that an object's degree of satisfaction can be nonzero for multiple predicates over the same base function, and in particular for two predicates that are normally thought of as opposites, such as Short and Tall .

## 12.4.1 Conjunction and Disjunction

As with logic and probability, we need to consider Boolean combinations of vague properties and to what degree these are taken to be satisfied. Negation poses no special problem: We take the degree to which the negation of a property is satisfied to be 1 minus the degree to which the property itself is satisfied, as with Tall and Short . In this case, reasoning with vague predicates is exactly like reasoning with probabilities, where Pr ( ¬ p ) = 1 -Pr ( p ).

Conjunctions and disjunctions, however, appear to be different. Suppose, for example, that we are looking for a candidate to train as a basketball player. We might be looking for someone who is tall, physically coordinated, strong, and so on. Imagine that we have a person who rates highly on each of these. Obviously this person should be considered a very good candidate. This suggests that the degree to which a person satisfies the conjoined criterion

<!-- formula-not-decoded -->

should not be the product of the degrees to which he or she satisfies each individual one. If there were a total of twenty criteria, say, and all were satisfied at the very high level of .95, we would not want to say the degree of satisfaction of the conjoined criterion was only .36 = (.95) 20 .

There is, consequently, a difference between the probability of satisfying the conjoined criterion-which, assuming independence, would be the product of the probabilities of satisfying each individual criterionand the degree to which the conjoined criterion is satisfied. Arguably, the degree to which an individual is P and Q is the minimum of the degrees to which the individual is P and is Q . Similarly, the degree to which a disjoined criterion is satisfied is best thought of as the maximum degree to which each individual criterion is satisfied.

## 12.4.2 Rules

One of the most interesting applications of vague predicates involves their use in production rules of the sort we saw in Chapter 7. In a typical

application of what is sometimes called fuzzy control , the antecedent of a rule will concern quantities that can be measured or evaluated, and the consequent will concern some control action. Unlike standard production systems where a rule either does or does not apply, here the antecedent of a rule will apply to some degree and the control action will be affected to a commensurate degree. In that regard, these rules work less like logical implications and more like continuous mappings between sets of variables. The advantage of rules using vague predicates is that they enable inferences even when the antecedent conditions are only partially satisfied. In this kind of a system, the antecedents apply to values from the same base functions and the consequent values are taken from the same base functions. The rules are usually developed in groups and are not taken to be significant independent of one another; their main goal is to work in concert to jointly affect the output variable. Rules of this sort have been used in a number of successful engineering applications (although why they were successful remains contentious).

Let us consider an example of a set of such rules. Imagine that we are trying to decide on a tip at a restaurant based on the quality of the food and service. Assume that service and food quality can each be described by a simple number on a linear scale (e.g., a number from 0 to 10). The amount of the tip will be characterized as a percentage of the cost of the meal, where, for example, the tip might normally be around 15%. We might have the following three rules:

1. If the service is poor or the food is rancid then the tip is stingy.
2. If the service is good then the tip is normal.
3. If the service is excellent or the food is delicious then the tip is generous.

In the last rule we see vague predicates like 'excellent,' 'delicious,' and 'generous,' and we imagine that in most circumstances the service will be excellent to some degree, the food will be delicious to some degree, and the resulting tip should be correspondingly generous to some degree. Of course, the other two rules will also apply to some degree and could temper this generosity. We assume that for each of the eight vague predicates mentioned in the rules (like 'rancid') we are given a degree curve relating the predicate to one of three base quantities: service, food quality, or tip. The problem we wish to solve is the following: Given a specific numeric rating for the service and another specific rating for the food, calculate a specific amount for the tip, subject to these rules.

One popular method used to solve this problem is as follows:

1. transform the inputs , that is, determine the degree to which each of the vague predicates used in the antecedents hold for each

of the inputs; in other words, use the given degree curves to determine the degree to which the predicates 'poor,' 'rancid,' 'good,' and so on apply for the given ratings of the inputs, service, and food.

For example, if we are given that the service rating is 3 out of 10 and the food rating is 8 out of 10, the degree curves might tell us that the service is excellent to degree 0.0 and that the food is delicious to degree 0.7.

2. evaluate the antecedents , that is, determine the degree to which each rule is applicable by combining the degrees of applicability of the individual predicates determined in the first step, using the appropriate combinations for the logical operators.
2. For the third rule in our example, the antecedent is the disjunction of the service being excellent and the food being delicious. Using the numbers from the previous step, we conclude that the rule applies to degree 0.7 (the maximum of 0.0 and 0.7). The other two rules are similar.
3. evaluate the consequents , that is, determine the degree to which the predicates 'stingy,' 'normal,' and 'generous' should be satisfied. The intuition is that the consequent in each rule should hold only to the degree that the rule is applicable.
4. For the third rule in our example, the consequent is the predicate 'generous.' We need to reconsider the degree curve for this predicate to ensure that we will be generous only to the degree that this third rule is applicable. One way to do this (but not the only way) is to cut off the given degree curve at a maximum of 0.7. The other two rules can be handled similarly.
4. aggregate the consequents , that is, obtain a single degree curve for the tip that combines the 'stingy,' 'normal,' and 'generous' ones in light of the applicability of the rules. The intuition is that each possible value for the tip should be recommended to the degree that it is supported by the rules in the previous step.
6. In our example, we take the three clipped curves for 'stingy,' 'normal,' and 'generous' from the previous step and we overlay them to form a composite curve whose value at any tip value is the maximum of the values given by the three individual curves. Other ways of combining these curves are possible, depending on what was done in the previous step.
5. 'defuzzify' the output , that is, use the aggregated degree curve to generate a weighted average value for the tip.

One way to do this in our example is to take the aggregated curve from the previous step and find the center of the area under the curve. This is the tip value for which there is as much weight for lower tip values as there is for higher tip values. The result is a recommended tip of 15.8%.

The five-step process is illustrated graphically in Figure 12.6. Starting with the arrows at the bottom left-hand side, we see the two input values for service and food. Immediately above, the degree curves for 'excellent' and 'delicious,' the antecedents of the third rule, are seen to intersect the given input values at 0.0 and 0.7. The maximum of these, 0.7, is projected to the right where it intersects the degree curve for 'generous,' the consequent of the third rule. Immediately to the right of this, we see this curve clipped at the value of 0.7. This clipped curve is then combined with the clipped curves for 'normal' and for 'cheap' just above

■ FIGURE 12.6

<!-- image -->

to produce the final aggregated curve in the bottom right-hand corner. The center of the area under this final curve is the point where the tip is 15.8%, the final output. In this example, the quality of the food was sufficient to compensate for the somewhat mediocre service, yielding a slightly more generous than normal tip.

## 12.4.3 A Bayesian Reconstruction

While the procedure just described appears to work well in many applications, it is hard to motivate it from a semantic point of view, and indeed, several incompatible variants have been proposed. 3 It has been suggested that despite the conceptual differences between degrees of belief and degrees of satisfaction (noted earlier), much of the reasoning with vague predicates can be recast more transparently in terms of subjective probability.

Under a subjective probability interpretation, we treat Tall , VeryTall , FairlyTall , and so on as ordinary predicates, true of a person in some interpretations and false in others. There are no 'borderline' cases: In some interpretations, a person whose height is 5'9' is tall, and in others not. Each of the base predicates, such as Tall , is associated with a base measure, such as height . We imagine that in addition to sentences like Tall ( bill ), we have atomic sentences like height ( bill ) = n where n is a number.

Turning now to probabilities, for each n , Pr ( height ( bill ) = n ) will be a number between 0 and 1, and the sum over all n must equal to 1. As we go from n = 4 feet to n = 8 feet, say, we expect to see some sort of bell-shaped curve around a mean of, say, 5'9'.

What do we expect for the curve for Pr ( height ( bill ) = n | Tall ( bill )) as we vary n ? We expect a bell curve again, but with a higher mean (say, 6'1') and perhaps sharper (less spread). By Bayes' rule, we know that

Pr ( height ( bill ) = n | Tall ( bill )) =

<!-- formula-not-decoded -->

What can we say about the curve for Pr ( Tall ( bill ) | height ( bill ) = n )? It has to be a curve such that when you multiply it by the original bell curve and then divide by a constant (i.e., Pr ( Tall ( bill ))), you get the second shifted sharper bell curve. Here's the main observation: If we draw this curve, going from n = 4 feet to n = 8 feet, what we need is exactly the sort of

3 Note in the restaurant example, for instance, that the impact that a degree curve has on the final tip depends on the area below that curve. A single spike at a particular value (representing a degree curve for a precise value) would have much less impact on the center-of-area calculation than a curve with a larger spread.

curve we have been calling the degree curve for tallness. In other words, the proposal in this reconstruction is to reinterpret 'degree of tallness for height of x ' as 'degree of belief in tallness given a height of x .'

What then happens to Boolean combinations of properties? Things work out as long as we are prepared to assume that

<!-- formula-not-decoded -->

This is allowed, provided we do not assume that α and β are independent. 4 Moreover, with this assumption, we derive that

<!-- formula-not-decoded -->

by using general properties of probability.

Finally, what about the production rules? In the given restaurant example, we want to calculate an aggregate tip given the service and food rating. In subjective terms, for a food rating of x and a service rating of y , the weighted average is defined by

<!-- formula-not-decoded -->

We do not have nearly enough information to calculate the joint probabilities of all the propositions involved. However, we will sketch some reasonable assumptions that would permit a subjective value to be computed.

First, observe that for any x , y , and z , the value we need,

<!-- formula-not-decoded -->

is equal to

<!-- formula-not-decoded -->

where G is Generous or its negation, N is Normal or its negation, and S is Stingy or its negation. Taking the first of these terms, we assume that the

4 When α and β are not independent, the only requirement on the probability of ( α ∧ β ) is that it be no larger than the probability of either one.

5 We assume a countable number of possible values for the tip. Otherwise, the summations here would have to be integrals.

tip is completely determined given G , N , and S , so that

<!-- formula-not-decoded -->

Applying Bayes' rule, we derive that this is equal to

<!-- formula-not-decoded -->

If we now assume that all tips are a priori equally likely, this is equal to

<!-- formula-not-decoded -->

For any value of u , it is the case that

<!-- formula-not-decoded -->

can be assumed to be

<!-- formula-not-decoded -->

which can be calculated from the given degree curves for Stingy , Generous , and Normal . This leaves us only with calculating

<!-- formula-not-decoded -->

which we can again assume to be

<!-- formula-not-decoded -->

To calculate these, we use the given production rules: We assume that the probability of a proposition like Generous is the maximum of the probability of the antecedents of all rules where it appears as a consequent. So, for example,

<!-- formula-not-decoded -->

is assumed to be equal to

<!-- formula-not-decoded -->

Taking the food quality to be independent of the service quality, this is equal to

<!-- formula-not-decoded -->

and for these we use the remaining degree curves for Excellent , Delicious , and so on. This completes the required calculation.

## 12.5 BIBLIOGRAPHIC NOTES

Theliterature on probability theory is quite extensive. A recent perspective on the area is given by Jaynes [200]. For a discussion of the foundations of probability, see von Mises [415], de Finetti [90, 91], and Jeffrey [201, 202].

Bayes' rule was introduced in [25]. The postulates for probability are due to Kolmogorov [221].

An early but still comprehensive treatment of uncertain reasoning in AI is the book by Pearl [320] (see also Pearl [321]). Jensen [203] gives an introduction to belief networks (Bayesian networks). Neapolitan [302] gives an overview of the use of probability in expert systems. The complexity of reasoning with belief networks is discussed by Cooper [79], and the difficulty of doing even approximate reasoning with the networks is considered by Dagum and Luby [82].

The example in Section 12.3.4 due to Charniak is taken from [68]. Resnik [350] provides an introduction to decision theory. For a discussion of influence diagrams, see Howard and Matheson [192].

The Dempster-Shafer theory of evidence grew out of work by Dempster [101], which was subsequently extended by Shafer [376]. For recent contributions, see Yager et al. [436] and a special issue of the International Journal of Approximate Reasoning [4].

The description of vague predicates in the text derives from work by Zadeh on fuzzy logic [438] and fuzzy sets [437]. For a critique of fuzzy logic, see Haack [173]. See also Dubois et al. [114] for a collection of readings on fuzzy sets. Wang [420] provides an introduction to fuzzy control. The particular scheme described in Section 12.4.2 is due to Mamdani [264].

Readings on uncertain reasoning are collected in Shafer and Pearl [378]. An overview of reasoning under uncertainty is given by Paris [315]. For a treatment of uncertainty and its relationship to other areas of knowledge representation and reasoning, including some of those covered in this book, see Halpern [177].
