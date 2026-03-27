# Knowiedge Representation and Reasoning

## INHERITANCE

As we saw in earlier chapters on frames and description logics, when we think about the world in an object-centered way we inevitably end up thinking in terms of hierarchies or taxonomies. This reflects the importance of abstraction, classification, and generalization in the enterprise of knowledge representation. Groups of things in the world naturally share properties, and we talk about them most concisely using words for abstractions like 'furniture' or 'situation comedy' or 'seafood.' Further, hierarchies allow us to avoid repeating representations-it is sufficient to say that 'elephants are mammals' to immediately know a great deal about them. Taxonomies of kinds of objects are so fundamental to our thinking about the world that they are found everywhere, especially when it comes to organizing knowledge in a comprehensible form for human consumption, in encyclopedias, dictionaries, scientific classifications, and so on.

What does reasoning with a taxonomy amount to? When we are told that elephants are mammals what we expect to conclude is that elephants (by and large) inherit the properties of mammals. In the kind of classification networks we built using description logics, inheritance was just a way of doing a certain type of logical reasoning in a graphically oriented way: If we have a network where the concept PianoConcerto is directly below Concerto , which is directly below MusicalWork , then instances of PianoConcerto inherit properties from MusicalWork because logically all instances of PianoConcerto are also instances of Concerto and thus also instances of MusicalWork . Similar considerations apply in the case of frames, although the reasoning there is not strict: If the :IS-A slot of frame AdultHighSchoolStudent points to HighSchoolStudent and HighSchool

Student points to Teenager , then instances of AdultHighSchoolStudent may inherit properties from HighSchoolStudent and in turn from Teenager , but we are no longer justified in concluding that an instance of AdultHighSchoolStudent must be an instance of Teenager . In both cases, however, 'can (instances of) a inherit properties from b ?' involves asking if we can get from a to b along some sort of path of generalization relationships.

In order to highlight the richness of this type of reasoning, in this chapter we are going to concentrate just on inheritance and generalization relationships among nodes in a network, suppressing a great deal of representational detail. This will also allow us to introduce a simple but fundamental form of default reasoning, which will be the topic of the next chapter.

## 10.1 INHERITANCE NETWORKS

In this chapter, we reduce the frames and descriptions of previous chapters to simple nodes that appear in inheritance networks , like the one expressed in Figure 10.1. For our discussion, we treat objectlike concepts, like Elephant , and properties, like Gray , equivalently as nodes. If we wanted to be more precise, we could use terms like GrayThing (for a Thing whose Color role was filled with the individual gray ), but for our purposes here that is not really necessary. Also, we normally will not distinguish which nodes at the bottom of the hierarchy stand for individuals like Clyde and which stand for kinds like Elephant . We will capitalize the names of both. We will use the following concepts in our discussion:

- ■ edges in the network, connecting one node directly to another. In Figure 10.1, Clyde · Elephant and Elephant · Gray are the two edges.

<!-- image -->

■

These represent instance or generalization relationships (Clyde is an elephant, an elephant is a gray thing).

- ■ paths included in the network; a path is a sequence of one or more edges. So edges are paths, and in Figure 10.1, Clyde · Elephant · Gray is the only other path.
- ■ conclusions supported by the paths. In Figure 10.1, three conclusions are supported: Clyde → Elephant ; Elephant → Gray ; and Clyde → Gray . The last conclusion is supported because the edges represent relationships that are transitive (and so Clyde is a gray thing).

Before getting into some of the interesting complications with inheritance networks, we begin with some simple cases.

## 10.1.1 Strict Inheritance

The simplest form of inheritance is the kind used in description logics and other systems based on classical logic: strict inheritance . In a strict inheritance network, conclusions are produced by the complete transitive closures of all paths in the network. Any traversal procedure for computing the transitive closure will do for determining the supported conclusions.

In a tree-structured strict inheritance network, inheritance is very simple. As in Figure 10.2, all nodes reachable from a given node are implied. In this figure, supported conclusions include the fact that Ben is gray and that Clyde is gray.

In a strict inheritance network that is a directed acyclic graph (DAG), the results are the same as for trees: All conclusions you can reach by

<!-- image -->

FIGURE 10.2

<!-- image -->

Strict Inheritance in a DAG

any path are supported. This includes conclusions found by traversing different branches upward from a node in question. Figure 10.3 illustrates a strict DAG. It says that Ernest is both a student and an employee. The network supports the conclusions that Ernest is an academic, as well as a taxpayer, and salaried.

Note that in this figure we introduce a negative edge with a bar through it, between Student and Illiterate , meaning that a student is not an illiterate thing. So edges in these networks have polarity -positive or negative. Thus the conclusion that Ernest is not illiterate is supported by the network in the figure. 1

Inheritance in directed acyclic networks is often called multiple inheritance when a node has more than one parent node; in such cases, because of the meaning of the edges, the node must inherit from all of its parents.

## 10.1.2 Defeasible Inheritance

In our study of frame systems, we saw numerous illustrations of a nonstrict inheritance policy. In these representations, inherited properties do not always hold; they can be defeated , or overridden. This is most obviously true in the case of default values for slots, such as the default origin of a trip. But a closer examination of the logic of

1 As we will see more precisely in Section 10.3, when a network contains negative edges, a path is considered to be zero or more positive edges followed by a single positive or negative edge.

frame systems such as those that we covered in Chapter 8 would suggest that in fact virtually all properties (and procedures) can be overridden. We call the kind of inheritance in which properties can be defeated defeasible inheritance .

In a defeasible inheritance scheme, one way to determine conclusions is by searching upward from a focus node -the one about which we are trying to draw a conclusion-and selecting the first version of the property being considered. An example will make this clear. In Figure 10.4 there is an edge from Clyde to Elephant and one from Elephant to Gray . There is also, however, a negative edge from Clyde directly to Gray . This network is intended to capture the knowledge that while elephants in general are gray, Clyde is not. Intuitively, if we were trying to find what conclusion this network supported about Clyde's color, we would first find the negative conclusion about Gray , because that is directly asserted of Clyde .

In general, what will complicate defeasible reasoning, and what will occupy us for much of this chapter, is the fact that different paths in a network can support conflicting conclusions and a reasoning procedure needs to decide which conclusion should prevail, if any. In the example, there is an argument for Clyde being gray: He is an elephant and elephants are gray; however, there is a 'better' argument for concluding that he is not gray, because this has been asserted of him specifically.

In some cases, we will not be able to say which conclusion is better or worse. In Figure 10.5 there is nothing obvious that tells us how to choose between the positive or negative conclusions about Nixon's pacifism. The network tells us that by virtue of his being a Quaker he is a pacifist; it also tells us that by virtue of his being a Republican, he is not. This type of network is said to be ambiguous .

<!-- image -->

Is Nixon a Pacifist or Not?

<!-- image -->

When exploring different accounts for reasoning under this kind of circumstance, we typically see two types of approaches: credulous (or brave or choice) accounts allow us to choose arbitrarily between conclusions that appear equally well supported; skeptical (or cautious) accounts are more conservative, often accepting only conclusions that are not contradicted by other paths. In the Nixon case, a credulous account would in essence flip a coin and choose one of Nixon → Pacifist or Nixon →¬ Pacifist , because either conclusion is as good as the other. A skeptical account would draw no conclusion about Nixon's pacifism.

## 10.2 STRATEGIES FOR DEFEASIBLE INHERITANCE

For DAGs with defeasible inheritance, we need a method for deciding which conclusion to choose (if any) when there are contradictory conclusions supported by different paths through the network. In this section, we examine two possible ways of doing this informally, before moving to a precise characterization of inheritance reasoning in the next section.

## 10.2.1 The Shortest Path Heuristic

Figure 10.6 shows two examples of defeasible inheritance networks that produce intuitively plausible conclusions. In the one on the left, we see that while Royal Elephants are elephants, and elephants are (typically) gray, Royal Elephants are not. Since Clyde is a Royal Elephant, it would be reasonable to assume he is not gray.

<!-- image -->

Shortest Path Heuristic

Todecide this in an automated way, the shortest path heuristic says that we should prefer conclusions resulting from shorter paths in the network. Because there are fewer edges in the path from Clyde to Gray that includes the negative edge than in the path that includes the positive edge, the negative conclusion prevails.

In the network on the right, we see the opposite polarity conclusion being supported. Whales are mammals, but mammals are typically not aquatic creatures. Whales are exceptional in that respect, and are directly asserted to be aquatic creatures. We infer using the shortest path heuristic that BabyBeluga is an AquaticCreature .

The intuition behind the shortest path heuristic is that it makes sense to inherit from the most specific subsuming class. If two superclasses up the chain disagree on a property (e.g., Gray vs. ¬ Gray ), we take the value from the more specific one, because that is likely to be more directly relevant. 2

2 A similar consideration arises in probabilistic reasoning in Chapter 12 regarding choosing what is called a 'reference class': Our degree of belief in an individual having a certain property depends on the most specific class he or she belongs to for which we have statistics.

■

Notice then that in defeasible inheritance networks not all paths count in generating conclusions. It makes sense to think of the paths in the network as arguments in support of conclusions. Some arguments are preempted by others. Those that are not we might call 'admissible.' The inheritance problem, then, is 'What are the admissible conclusions supported by the network?'

## 10.2.2 Problems with Shortest Path

While intuitively plausible, and capable of producing correct conclusions in many cases, the shortest path heuristic has serious flaws. Unfortunately, it can produce intuitively incorrect answers in the presence of redundant edges-those that are already implied by the basic network. Look at the network in Figure 10.7. The edge labeled q is simply redundant, in that it is clear from the rest of the network that Clyde is unambiguously an elephant. But by creating an edge directly from Clyde

<!-- image -->

FIGURE 10.7

## ■ FIGURE 10.8

Very Long Paths to Elephant we have inadvertently changed the polarity of the conclusion about Clyde's color. The path from Clyde to Gray that goes through edge q is now shorter (length = 2) than the one with the negative edge from RoyalElephant to Gray (length = 3). So the inclusion of an edge that is already implicitly part of the network undermines the shortest path heuristic.

Another problem with the shortest path heuristic is the fact that the length of a path through the network does not necessarily reflect anything salient about the domain. Depending on the problem or application, some paths may describe object hierarchies in excruciating detail, whereas others may be very sketchy. Just because an inheritance chain makes many fine-grained distinctions, there should not be a bias against it in drawing conclusions. Figure 10.8 illustrates in a somewhat extreme way how this causes problems. The left-hand path has a very large number of nodes in it and ends with a positive edge. The right-hand path has just one more edge and ends with a negative edge. So for this network the shortest path heuristic supports the positive conclusion. But if we were to add another two edges-anywhere in the path-to the left-hand side, the conclusion would be reversed. This seems rather silly; the network should be considered ambiguous in the same manner as the one in Figure 10.5.

## 10.2.3 Inferential Distance

Shortest path is what is considered to be a preemption strategy , which allows us to make admissibility choices among competing paths. It tries

•

•

<!-- image -->

to provide what is called a specificity criterion , matching our intuition that more specific information about an item is more relevant than information more generally true about a broader class of items of which it is a member.

As we have seen, shortest path has its problems. Fortunately, it is not the only possible specificity criterion. A more plausible strategy is inferential distance , which rather than being linear distance based, is topologically based.

Consider Figure 10.7 once again. Starting at the node for Clyde , we would like to say that RoyalElephant is more specific than Elephant despite the redundant edge q because there is a path to Elephant that passes through RoyalElephant . Because it is more specific, we then prefer the negative edge from RoyalElephant to Gray over the positive one from Elephant to Gray . More generally, a node a is considered closer to node b than to node c according to inferential distance if and only if there is a path from a to c through b , regardless of the actual length of any paths from a to b and to c .

This criterion handles the earlier simple cases of inheritance from Figure 10.6. Furthermore, in the case of the ambiguous network of Figure 10.8, inferential distance prefers neither conclusion, as desired.

Unfortunately, inferential distance has its own problems. What should happen, for example, when the path from a through b to c is itself contradicted by another path? Rather than attempt to patch the definition to deal with such problematic cases, we will consider a different formalization of inheritance that incorporates a version of inferential distance as well as other reasonable accounts of defeasible inheritance networks.

## 10.3 A FORMAL ACCOUNT OF INHERITANCE NETWORKS

The discussion so far has been intended to convey some of the intent and issues behind defeasible inheritance networks, but has been somewhat informal. The ideas in these networks can be captured and studied in a much more formal way. We here briefly present one of the clearer formal accounts of inheritance networks (there are many that are impenetrable), owing to Lynn Stein.

An inheritance hierarchy /Gamma1 = 〈 V , E 〉 is a directed, acyclic graph with positive and negative edges, intended to denote '(normally) is-a' and '(normally) is-not-a,' respectively ( V are the nodes, or vertices, in the graph; E are the edges). Positive edges will be written as ( a · x ) and negative edges will be written as ( a · ¬ x ).

A positive path is a sequence of one or more positive edges a · . . . · x . A negative path is a sequence of zero or more positive edges followed

by a single negative edge: a · . . . · v · ¬ x . A path is either a positive or negative path.

Note that there are no paths with more than one negative edge, although a negative path could have no positive edges (i.e., be just a negative edge).

A path (or argument ) supports a conclusion in the following ways:

- ■ a · . . . · x supports the conclusion a → x ( a is an x );
- ■ a · . . . · v · ¬ x supports the conclusion a /negationslash→ x ( a is not an x ).

A single conclusion can be supported by many arguments. However, not all arguments are equally believable. We now look at what makes an argument prevail, given other arguments in the network. This stems from a formal definition of admissibility:

/Gamma1 supports a path if the corresponding set of edges are in E , and the path is admissible according to the definition that follows. The hierarchy supports a conclusion a → x (or a /negationslash→ x ) if it supports some corresponding path between a and x .

A path a · s 1 · . . . · sn · ( ¬ ) x is admissible if every edge in it is admissible with respect to a .

An edge v · ( ¬ ) x is admissible in /Gamma1 with respect to a if there is a positive path a · s 1 · . . . sn · v ( n ≥ 0) in E and

1. each edge in a · s 1 · . . . sn · v is admissible in /Gamma1 with respect to a (recursively);
2. no edge in a · s 1 · . . . sn · v is redundant in /Gamma1 with respect to a (discussed later);
3. no intermediate node a , s 1, . . . , sn is a preemptor of v · ( ¬ ) x with respect to a (discussed later).

So, an edge is admissible with respect to a if there is a nonredundant, admissible path leading to it from a that contains no preempting intermediaries. This situation is sketched in Figure 10.9.

<!-- image -->

## ■ FIGURE 10.9

## ■ FIGURE 10.10

A Preempting Node

The definitions of preemption along a path and of redundancy will complete the basic formalization:

A node y along path a · . . . · y · . . . · v is a preemptor of v · x ( v · ¬ x ) with respect to a if y · ¬ x ∈ E ( y · x ∈ E ). For example, in Figure 10.10, the node Whale preempts the negative edge from Mammal to AquaticCreature with respect to both Whale and BlueWhale .

A positive edge b · w is a redundant in /Gamma1 with respect to node a if there is some positive path b · t 1 · . . . · tm · w ∈ E ( m ≥ 1) for which

1. each edge in b · t 1 · . . . · tm is admissible in /Gamma1 with respect to a (i.e., none of the edges are themselves preempted);
2. there are no c and i such that c · ¬ ti is admissible in /Gamma1 with respect to a ;
3. there is no c such that c · ¬ w is admissible in /Gamma1 with respect to a .

By this definition, the edge labeled q in Figure 10.10 is redundant with respect to BlueWhale . The definition of redundancy for a negative edge is analogous.

<!-- image -->

## 10.3.1 Extensions

Now that we have covered the basics of admissibility and preemption, we can finally look at how to calculate what conclusions should be believed given an inheritance network. As noted in Section 10.1.2, we do not expect an ambiguous network to specify a unique set of conclusions. We use the term extension to mean a possible set of beliefs supported by the network. Ambiguous networks will have multiple extensions. More formally, we have the following:

/Gamma1 is a-connected iff for every node x in /Gamma1 , there is a path from a to x , and for every edge v · ( ¬ ) x in /Gamma1 , there is a positive path from a to v . In other words, every node and edge is reachable from a .

/Gamma1 is (potentially) ambiguous with respect to node a at x if there is some node x ∈ V such that both a · s 1 · . . . · sn · x and a · t 1 · . . . · tm · ¬ x are paths.

A credulous extension of an inheritance hierarchy /Gamma1 with respect to a node a is a maximal unambiguous a -connected subhierarchy of /Gamma1 with respect to a .

So if X is a credulous extension of /Gamma1 , then adding an edge of /Gamma1 to X makes X either ambiguous or not a -connected.

Figure 10.11 illustrates an ambiguous network and Figure 10.12 shows its two credulous extensions. Note that adding the edge from Mammal

■ FIGURE 10.11

<!-- image -->

<!-- image -->

Two Credulous Extensions to MilkProducer in the extension on the left would cause that extension to no longer be a -connected (where a is Platypus ), because there is no positive path from Platypus to Mammal . Adding the edge from FurryAnimal to Mammal in the extension on the left, or the edge from EggLayer to Mammal in the extension on the right, would make the extensions ambiguous. Thus, both extensions in the figure are credulous extensions.

Credulous extensions do not incorporate any notion of admissibility or preemption. For example, the network of Figure 10.4 has two credulous extensions with respect to node Clyde . However, given our earlier discussion and our intuition about reasoning about the natural world, we would like our formalism to rule out one of these extensions. This leads us to a definition of preferred extensions :

Let X and Y be credulous extensions of /Gamma1 with respect to a node a . X is preferred to Y iff there are nodes v and x such that

- ■ X and Y agree on all edges whose endpoints precede v topologically;
- ■ there is an edge v · x (or v · ¬ x ) that is inadmissible in /Gamma1 ; and
- ■ this edge is in Y but not in X .

A credulous extension is a preferred extension if there is no other credulous extension that is preferred to it.

A Preferred Credulous Extension

<!-- image -->

The key part of this definition is that it appeals to the notion of admissibility defined earlier. So, for example, for the /Gamma1 shown in Figure 10.4, the extension on the left in Figure 10.13 is a preferred extension, whereas the one on the right is not. If we use the assignment a = Clyde , v = Elephant , and x = Gray , we can see that the two extensions agree up to Elephant , but the edge Elephant · Gray is not admissible because it has a preemptor, Clyde , and that edge is in the extension on the right but not on the left.

## 10.3.2 Some Subtleties of Inheritance Reasoning

Although we have detailed some reasonable formal definitions that allow us to distinguish between different types of extensions, an agent still needs to make a choice based on such a representation of what actually to believe. The extensions offer sets of consistent conclusions, but one's attitude toward such extensions can vary. Different forms of reasoning have been proposed based on the type of formalization we have presented here:

- ■ credulous reasoning : Choose a preferred extension, perhaps arbitrarily, and believe all of the conclusions supported by it.
- ■ skeptical reasoning : Believe the conclusions supported by any path that is present in all preferred extensions.
- ■ ideally skeptical reasoning : Believe the conclusions that are supported by all preferred extensions. This is subtly different from skeptical reasoning, in that these conclusions may be supported by different paths in each extension. One significant consequence

of this is that ideally skeptical reasoning cannot be computed in a path-based way.

One final point to note is that our emphasis in this chapter has been on 'upward' reasoning: In each case, we start at a node and see what can be inherited from its ancestor nodes further 'up' the tree. There are actually many variations on this definition, and none has emerged as the agreed upon, or 'correct' one. One alternative, for example, looks from the top and sees what propagates downward through the network.

In Chapter 11, we will reconsider in more general logical terms the kind of defeasible reasoning seen here in inheritance networks. We will study some very expressive representation languages for this that go well beyond what can be represented in a network. Although these languages have a clear logical foundation, we will see that it is quite difficult to get them to emulate in a convincing way the subtle path-based account of reasoning we have investigated here.

## 10.4 BIBLIOGRAPHIC NOTES

Inheritance networks, as described in the text, grew out of a more general-purpose representation formalism that used inheritance, known as semantic networks . Early and influential work in this area, inspired by the semantics of verbs and nouns in natural language, was done by Quillian [335, 336] and, for the application of computer vision, Winston [427]. Other important semantic network systems include Fahlman's NETL [124] and Shapiro's SNePS [381], which is still in use today (see, for example, [382]) and has also been used to develop a system for belief revision [270, 383]. For a more recent collection of articles on semantic networks, see Sowa [393].

Theideasinsemanticnetworkswererefinedbyanumberofresearchers trying to give such networks a clear semantics, most notably Woods [430] and Brachman [40, 42, 43] (see also the collections by Findler [130], LehmannandRodin[232], and Lenzerini et al. [236]). The work by Brachman eventually led to the development of description logics, described in Chapter 9.

The formal characterization of inheritance networks presented here is due to Stein [398] (see also [396, 397]). Variants of the definition, and the problems they raise, are discussed by Touretzky et al. [413]. Etherington and Reiter [122] studied exceptions in inheritance networks using default logic (see Chapter 11) and pointed out inadequacies with the shortest path heuristic. The notion of inferential distance is examined in Touretzky [412]. The conceptual graph [392] combines ideas from inheritance networks and Peirce's existential graphs [323, 325, 355], a graphical form

of logic (allowing for propositional, first-order, and even some forms of modal logic).
