# Knowiedge Representation and Reasoning

## STRUCTURED DESCRIPTIONS

In Chapter 8, we looked at knowledge organization inspired by our natural tendency to think in terms of categories of objects . However, the frame representation seen there focused more on the organization and invocation of procedures than on inferences about the objects and categories themselves. Reasoning about objects in everyday thinking goes well beyond the simple cascaded computations seen in that chapter, and is based on considerations like the following:

- ■ objects naturally fall into categories (e.g., my pet is a dog, my wife is a physician), but are very often thought of as being members of multiple categories (e.g., I am an author, an employee, and a father);
- ■ categories can be more general or more specific than others (e.g., Westie and Schnauzer are types of dogs, a rheumatologist is a type of physician, a father is a type of parent);
- ■ in addition to generalization being common for categories with simple names, it is also natural for those with more complex descriptions (e.g., a part-time employee is an employee, a Canadian family with at least one child is a family, a family with three children is a family that is not childless);
- ■ objects have parts, sometimes in multiples (e.g., books have titles, tables have legs, automobiles have wheels);
- ■ the relationships among an object's parts is essential to its being considered a member of a category (e.g., a stack of bricks is not the same as a pile of the very same bricks).

In this chapter we will delve into representation techniques that look more directly at these aspects of objects and categories than frames did. In focusing on the more declarative aspects of an object-oriented representation, our analysis will take us back to concepts like predicates and entailment from FOL. But as we shall see, what matters about these predicates and the kind of entailments we will consider here will be quite different.

## 9.1 DESCRIPTIONS

Before we look at the details of a formal knowledge representation language in the next section, one useful way to get our bearings is to think in terms of the expressions of a natural language like English. In our discussion of knowledge in Chapter 1, and in our presentation of FOL, we focused mainly on sentences , because it is sentences, after all, that express what is known. Here, we want to talk about noun phrases . Like sentences, noun phrases can be simple or complex, and they give us a nice window onto our thinking about objects.

## 9.1.1 Noun Phrases

Recall that in our introduction to expressing knowledge in FOL-like languages (Chapter 3), we represented categories of objects with one-place predicates using common nouns like Company ( x ), Knife ( x ), and Contract ( x ). But there is more to noun phrases than just nouns. To capture more interesting types of nominal constructions, such as 'a hunter-gatherer' or 'a man whose children are all female,' we would need predicates with internal structure.

For example, if we had a truly compound predicate like

Hunter&amp;Gatherer ( x ), then we would expect that for any x for which Hunter&amp;Gatherer ( x ) was true, both Hunter ( x ) and Gatherer ( x ) would also be true. 1 Most important, this connection among the three predicates would hold not by virtue of some fact believed about the world, but by definition of what we meant by the compound predicate.

Similarly, we would expect that if Child ( x , y ) and FatherOfOnlyGirls ( x ) were both true, y would have to be a girl, again (somehow), by definition. Note that this would be so even if we had a simple name that served as an abbreviation for a concept like this, which is very often the case

1 We are using the '&amp;' and complex predicate names suggestively here; we will introduce formal machinery shortly.

in natural language (e.g., Teenager is synonymous with PersonWithAgeBetween13and19 ).

Traditional first-order logic does not provide any tools for dealing with compound predicates of this sort. In a sense, the only noun phrases in FOL are the nouns. But given the prominence and naturalness of such constructs in natural language, it is worthwhile to consider knowledge representation machinery that does provide such tools. Because a logic that would allow us to manipulate complex predicates would be working mainly with descriptions , we call a logical system based on these ideas a description logic (DL). 2

## 9.1.2 Concepts, Roles, and Constants

Looking at our earlier examples, we can already see that two sorts of nouns are involved: There are category nouns like Hunter , Teenager , and Girl describing basic classes of objects, and there are relational nouns like Child and Age that describe objects that are parts or attributes or properties of other objects. 3 We saw a similar distinction in Chapter 8 between a frame and a slot. In a description logic, we refer to the first type of description as a concept and to the second type as a role .

As with frames, we will think of concepts as being organized into a generalization hierarchy where, for example, Hunter&amp;Gatherer is a specialization of Hunter . However, we will see that much of the generalization hierarchy in a description logic follows logically from the meaning of the compound concepts involved, quite unlike the case with frames where hierarchies were stipulated by the user. As we will see, much of the reasoning performed by a description logic system centers around automatically computing this generalization relation.

For simplicity, we will not consider roles to be organized hierarchically in this way except briefly in Section 9.6. In contrast to the slots in frame systems, however, roles will be allowed to have multiple fillers. This way we can naturally describe a person with several children, a function with multiple arguments, a desk with many drawers, or a wine made from more than one type of grape.

Finally, although much of the reasoning we perform in a description logic concerns generic categories, we will want to know how these descriptions apply to individuals as well. Consequently, we will also include constants like johnSmith in our description logic language.

2 Other names used in the literature include 'terminological logics,' 'term subsumption systems,' 'taxonomic logics,' or even 'KL-One-like systems,' because of their origin in early work on a representation system called KL-One.

3 Many nouns can be used both ways. For example, 'child' can refer to a relation (the inverse of parent) or a category (a person of a young age).

## 9.2 A DESCRIPTION LANGUAGE

Webegin here with the syntax of a very simple but illustrative description logic language that we call DL . Like FOL, DL has two types of symbols: logical symbols, which have a fixed meaning or use, and nonlogical symbols, which are application-dependent. There are four sorts of logical symbols in DL :

1. punctuation : '[,' '],' '(,' ')';
2. positive integers : 1, 2, 3, etc.;
3. concept-forming operators : ' ALL ,' ' EXISTS ,' ' FILLS ,' ' AND ';
4. connectives : ' /subsetsqequal ,' ' . = ,' ' → .'

We distinguish three sorts of nonlogical symbols in DL :

1. atomic concepts , written in capitalized mixed case, e.g., Person , WhiteWine , FatherOfOnlyGirls ; DL also has a special atomic concept, Thing ;
2. roles , written like atomic concepts, but preceded by ' : ,' e.g., :Child , :Height , :Employer , :Arm ;
3. constants , written in uncapitalized mixed case, e.g., desk13 , maryAnnJones .

There are four types of legal syntactic expressions in DL : constants , roles (both seen earlier), concepts , and sentences . We use c and r to range over constants and roles, respectively, d and e to range over concepts, and a to range over atomic concepts. The set of concepts of DL is the least set satisfying the following:

- ■ every atomic concept is a concept;
- ■ if r is a role and d is a concept, then [ ALL r d ] is a concept;
- ■ if r is a role and n is a positive integer, then [ EXISTS nr ] is a concept;
- ■ if r is a role and c is a constant, then [ FILLS r c ] is a concept;
- ■ if d 1 . . . dn are concepts, then [ AND d 1 . . . dn ] is a concept.

Finally, there are three types of sentences in DL :

- ■ if d 1 and d 2 are concepts, then ( d 1 /subsetsqequal d 2) is a sentence;
- ■ if c is a constant and d is a concept, then ( c → d ) is a sentence.
- ■ if d 1 and d 2 are concepts, then ( d 1 . = d 2) is a sentence;

A KB in a description logic like DL is considered to be any collection of sentences of this form.

What are these syntactic expressions supposed to mean? Constants are intended to stand for individuals in some application domain as they did in FOL, atomic concepts (and indeed all concepts in general) are intended to stand for categories or classes of individuals, and roles are intended to stand for binary relations over those individuals.

As for the complex concepts, their meanings are derived from the meanings of their parts the way the meanings of noun phrases are. Imagine that we have a role r standing for some binary relation. Then the concept [ EXISTS n r ] stands for the class of individuals in the domain that are related by relation r to at least n other individuals. So the concept [ EXISTS 1 :Child ] could represent someone who was not childless. Next, imagine that constant c stands for some individual; then the concept [ FILLS r c ] stands for those individuals that are r -related to that individual. So [ FILLS :Cousin vinny ] would then represent someone, one of whose cousins was Vinny. Next, imagine that concept d stands for some class of individuals; then the concept [ ALL r d ] stands for those individuals who are r -related only to elements of that class. For example, [ ALL :Employee UnionMember ] describes something whose employees, if any, are all union members. Finally, the concept [ AND d 1 . . . dn ] stands for anything that is described by d 1 and . . . dn .

Turning now to sentences, these expressions are intended to be true or false in the domain, as they would be in FOL. Imagine that we have two concepts d 1 and d 2, standing for two classes of individuals, and a constant c , standing for some individual. Then ( d 1 /subsetsqequal d 2) says that concept d 1 is subsumed by concept d 2, that is, all individuals that satisfy d 1 also satisfy d 2. For example, ( Surgeon /subsetsqequal Doctor ) says that any surgeon is also a doctor (among other things). Similarly, ( d 1 . = d 2) will mean that the two concepts are equivalent , that is, the individuals that satisfy d 1 are precisely those that satisfy d 2. This is just a convenient way of saying that both ( d 1 /subsetsqequal d 2) and ( d 2 /subsetsqequal d 1) are true. Finally, ( c → d ) says that the individual denoted by c satisfies the description expressed by concept d .

While the sentences of DL are all atomic, it is easy to create complex concepts. For example,

## [ AND Wine

[ FILLS :Color red ] [ EXISTS 2 :GrapeType ]]

would represent the category of a blended red wine (literally, a wine, one of whose colors is red, and which has at least two types of grape in it).

A typical sentence in a description logic KB is one that assigns a name to a complex concept:

( ProgressiveCompany . = [ AND Company

[ EXISTS 7 :Director ]

[ ALL

:Manager [ AND Woman

[ FILLS :Degree phD ]]]

[ FILLS

:MinSalary $24.00/hour ]])

The concept on the right-hand side represents the notion of a company with at least seven directors, and all of whose managers are women with Ph.D.s and whose minimum salary is $24.00/hour. The sentence as a whole says that ProgressiveCompany , as a concept, is equivalent to the one on the right. If this sentence is in a KB, we consider ProgressiveCompany to be fully defined in the KB, that is, we have a set of necessary and sufficient conditions for being a ProgressiveCompany , exactly expressed by the right-hand side. If we used the /subsetsqequal connective instead, the sentence would say only that ProgressiveCompany as a concept was subsumed by the one on the right. Without a . = sentence in the KB defining it, we consider ProgressiveCompany to be a primitive concept in that we only have necessary conditions it must satisfy. As a result, although we could draw conclusions about an individual ProgressiveCompany once we were told it was one, we would not have a way to recognize an individual definitively as a ProgressiveCompany .

## 9.3 MEANING AND ENTAILMENT

Aswesawintheprevioussection, there are four different sorts of syntactic expressions in a description logic-constants, roles, concepts, and sentences-with different intended uses. In this section, we will explain precisely what these expressions are supposed to mean, and under what circumstances a collection of sentences in this logic entails another. As in ordinary FOL, it is this entailment relation that a description logic reasoner will be required to calculate.

## 9.3.1 Interpretations

The starting point for the semantics of description logics is the interpretation , just as it was for FOL. An interpretation /Ifractur for DL is a pair 〈 D , I 〉 as before, where D is any set of objects called the domain of the interpretation, and I is a mapping called the interpretation mapping from the nonlogical symbols of DL to elements and relations over D ,

where

1. for every constant c , I [ c ] ∈ D ; 4
2. for every atomic concept a , I [ a ] ⊆ D ;
3. for every role r , I [ r ] ⊆ D × D .

Comparing this to FOL, we can see that constants have the same meaning as they would as terms in FOL, that atomic concepts are understood as unary predicates, and that roles are understood as binary predicates. The set I [ d ] associated with a concept d in an interpretation is called its extension , and I is sometimes called an extension function.

As we have emphasized, a distinguishing feature of description logics is the existence of nonatomic concepts whose meanings are completely determined by the meanings of their parts. For example, the extension of [ AND Doctor Female ] is required to be the intersection of the extension of Doctor and that of Female . More generally, we can extend the definition of I to all concepts as follows:

- ■ for the distinguished concept Thing , I [ Thing ] = D ;
- ■ I [[ EXISTS n r ]] = { x ∈ D | there are at least n distinct y such that 〈 x , y 〉 ∈ I [ r ]} ;
- ■ I [[ ALL r d ]] = { x ∈ D | for any y , if 〈 x , y 〉 ∈ I [ r ] , then y ∈ I [ d ] };
- ■ I [[ FILLS r c ]] = { x ∈ D | 〈 x , I [ c ]〉 ∈ I [ r ] };
- ■ I [[ AND d 1 . . . dn ]] = I [ d 1 ] ∩ . . . ∩ I [ dn ] .

So if we are given an interpretation /Ifractur , with an interpretation mapping for constants, atomic concepts, and roles, these rules tell us how to find the extension of any concept.

## 9.3.2 Truth in an Interpretation

Given an interpretation, we can now specify which sentences of DL are true and which are false according to that interpretation. A sentence ( c → d ) will be true when the object denoted by c is in the extension of d ; a sentence ( d /subsetsqequal d ′ ) will be true when the extension of d is a subset of the extension of d ′ ; a sentence ( d . = d ′ ) will be true when the extension of d is the same as that of d ′ . More formally, given an interpretation /Ifractur = 〈 D , I 〉 , we say that α is true in /Ifractur , written /Ifractur | = α , according to these rules:

4 Note that, as in FOL, different constants can map to the same individual in the domain.

Assume that d and d ′ are concepts, and that c is a constant.

1. /Ifractur | = ( c → d ) iff I [ c ] ∈ I [ d ] ;
3. /Ifractur | = ( d . = d ′ ) iff I [ d ] = I [ d ′ ] .
2. /Ifractur | = ( d /subsetsqequal d ′ ) iff I [ d ] ⊆ I [ d ′ ] ;

AsinFOL,wewillalsousethenotation /Ifractur | = S , where S is a set of sentences, to mean that all the sentences in S are true in /Ifractur .

## 9.3.3 Entailment

The definition of entailment in DL is exactly like it is in FOL. Let S be a set of sentences, and α any individual sentence. We say that S logically entails α , which we write S | = α , if and only if for every interpretation /Ifractur , if /Ifractur | = S then /Ifractur | = α . As a special case of this definition, we say that a sentence α is logically valid , which we write | = α , when it is logically entailed by the empty set.

There are two basic sorts of reasoning we will be concerned with in description logics: determining whether or not some constant c satisfies a certain concept d , and determining whether or not a concept d is subsumed by another concept d ′ . Both of these involve calculating entailments of a KB: In the first case, we need to determine if the KB entails ( c → d ), and in the second case, if the KB entails ( d /subsetsqequal d ′ ). So, as in FOL, reasoning in a description logic means calculating entailments.

Note that in some cases the entailment relationship will hold because the sentences themselves are valid. For example, consider the sentence

([ AND Doctor Female ] /subsetsqequal Doctor ).

This sentence is valid according to the definition just mentioned: The sentence must be true in every interpretation /Ifractur because no matter what extension it assigns to Doctor and Female , the extension of the AND concept (which is the intersection of the two sets) will always be a subset of the extension of Doctor . Consequently, for any KB, the first concept is subsumed by the second-in other words, a female doctor is always a doctor. Similarly, the sentence

<!-- formula-not-decoded -->

is valid: The sentence must be true in every interpretation /Ifractur because no matter what extension it assigns to john , it must be an element of D , which is the extension of Thing . Consequently, for any KB, the constant satisfies that concept-in other words, the individual John is always something.

In more typical cases, the entailment relationship will depend on the sentences in the KB. For example, if a knowledge base, KB, contains the sentence

( Surgeon /subsetsqequal Doctor ), then we get the following entailment:

KB | = ([ AND Surgeon Female ] /subsetsqequal Doctor ).

To see why, consider any interpretation /Ifractur , and suppose that /Ifractur | = KB. Then, for this interpretation, the extension of Surgeon is a subset of that of Doctor , and so the extension of the AND concept (that is, the intersection of the extensions of Surgeon and Female ) must also be a subset of that of Doctor . So for this KB, the AND concept is subsumed by Doctor : If a surgeon is a doctor (among other things), then a female surgeon is also a doctor. This conclusion would also follow if instead of ( Surgeon /subsetsqequal Doctor ), the KB were to contain

( Surgeon . = [ AND Doctor [ FILLS :Specialty surgery ]]).

In this case we are defining a surgeon to be a certain kind of doctor, which again requires the extension of Surgeon to be a subset of that of Doctor . With the empty KB, on the other hand, there would be no subsumption relation, because we can find an /Ifractur where the extension of the AND concept is not a subset of the extension of Doctor : Let D be the set of all integers, and let I assign Doctor to the empty set, and both Surgeon and Female to the set of all integers.

## 9.4 COMPUTING ENTAILMENTS

As stated, there are two major types of reasoning that we care about with a description logic: Given a knowledge base, KB, we want to be able to determine if KB | = α for sentences α of the form

- ■ ( c → d ), where c is a constant and d is a concept; and
- ■ ( d /subsetsqequal e ), where d and e are both concepts. 5

In fact, the first of these depends on being able to handle the second, and so we begin by considering how to compute subsumption. As with

5 As noted, KB | = ( d . = e ) if and only if KB | = ( d /subsetsqequal e ) and KB | = ( e /subsetsqequal d ).

Resolution for FOL, the key fact about the symbol-level computation that we are about to present is that it is correct (sound and complete) relative to the knowledge-level definition of entailment given earlier.

## 9.4.1 Simplifying the Knowledge Base

First, it can be shown that subsumption entailments are unaffected by the presence of sentences of the form ( c → d ) in the KB. In other words, if KB ′ is just like KB except that all the ( c → d ) sentences have been removed, then it can be shown that KB | = ( d /subsetsqequal e ) if and only if KB ′ | = ( d /subsetsqequal e ). 6 So we can assume that for subsumption questions, the KB in question contains no ( c → d ) sentences.

Furthermore, we can eliminate sentences of the form ( d /subsetsqequal e ) from the KB, replacing them by sentences of the form ( d . = [ AND e a ] ), where a is a new atomic concept used nowhere else. In other words, to think of d as a primitive sort of e is the same as thinking of it as being defined to be exactly those e things that also satisfy some new unaccounted-for concept a .

For pragmatic purposes, it is useful to make the following restriction: We insist that the left-hand sides of the . = sentences in the KB be atomic concepts other than Thing and that each atom appears on the left-hand side of a sentence exactly once in the KB. We can think of such sentences as providing definitions of the atomic concepts. We will, however, still be able to compute KB | = α for sentences α of the more general form (e.g., subsumption between two complex concepts). Finally, we assume that the . = sentences in the KB are acyclic . Informally we want to rule out a KB like

<!-- formula-not-decoded -->

which has a cycle ( d 1, d 2, d 3, d 1). While this type of cycle is meaningful in our semantics, it complicates the calculation of subsumption.

With these restrictions in place, to determine whether KB | = ( d /subsetsqequal e ) it will be sufficient to do the following:

1. using the definitional declarations ( . = ) in KB, put d and e into a special normalized form;
2. determine whether each part of the normalized e is accounted for by some part of the normalized d .

6 This would not hold if the sentences involving constants could be inconsistent.

So subsumption in a description logic KB reduces to a question about a structural relationship between two normalized concepts. 7

## 9.4.2 Normalization

Normalization in description logics is similar in spirit to the derivation of normal forms like CNF in FOL. During this phase, we draw some inferences, but only small, obvious ones. This preprocessing makes the subsequent structure-matching step straightforward.

Normalization applies to one concept at a time and involves a small number of steps. Here we outline the steps and then review the whole process on a larger expression.

1. expand definitions: Any atomic concept that appears as the lefthand side of a . = sentence in the KB is replaced by its definition. For example, if we have the following sentence in KB,

( Surgeon . = [ AND Doctor [ FILLS :Specialty surgery ]]), then the concept [ AND . . . Surgeon . . . ] expands to [ AND . . . [ AND Doctor [ FILLS :Specialty surgery ]] . . . ].

2. flatten the AND operators: Any subconcept of the form

<!-- formula-not-decoded -->

can be simplified to [ AND . . . d 1 . . . d n . . . ].

3. combine the ALL operators: Any subconcept of the form

<!-- formula-not-decoded -->

can be simplified to [ AND . . . [ ALL r [ AND d 1 d 2]] . . . ].

4. combine EXISTS operators: Any subconcept of the form

<!-- formula-not-decoded -->

can be simplified to the concept [ AND . . . [ EXISTS n r ] . . . ], where n is the maximum of n 1 and n 2.

7 There are other ways of computing subsumption; this is probably the most common and direct way that takes concept structure into account.

5. deal with Thing : Certain concepts are vacuous and should be removed as an argument to AND : Thing , [ ALL r Thing ], and AND with no arguments. In the end, the concept Thing should only appear if this is what the entire expression simplifies to.
6. remove redundant expressions: Eliminate any expression that is an exact duplicate of another within the same AND expression.

To normalize a concept, these operations can be applied repeatedly in any order and at any level of embedding within ALL and AND operators. The process only terminates when no further steps are applicable.

In the end, the result of a normalization is either Thing , an atomic concept, or a concept of the following form:

```
[ AND a 1 . . . am [ FILLS r 1 c 1 ] . . . [ FILLS rm ′ cm ′ ] [ EXISTS n 1 s 1 ] . . . [ EXISTS nm ′′ sm ′′ ] [ ALL t 1 e 1 ] . . . [ ALL tm ′′′ em ′′′ ] ]
```

where the ai are primitive atomic concepts other than Thing , the ri , si , and ti are roles, the ci are constants, the ni are positive integers, and the ei are themselves normalized concepts. We call the arguments to AND in a normalized concept the components of the normalized concept. In fact, we can think of Thing itself as an AND that has no components, and an atomic concept as an AND with one component.

To illustrate the normalization process, we consider an example. Assume that KB has the following definitions:

```
WellRoundedCo . = [ AND Company [ ALL :Manager [ AND B-SchoolGrad [ EXISTS 1 :TechnicalDegree ]]]] HighTechCo . = [ AND Company [ FILLS :Exchange nasdaq ] [ ALL :Manager Techie ]] Techie . = [ EXISTS 2 :TechnicalDegree ]
```

These definitions amount to a WellRoundedCo being a company whose managers are business school graduates who each have at least one technical degree, a HighTechCo being a company listed on the NASDAQ whose managers are all Techies, and a Techie being someone with at least two technical degrees.

Given these definitions, let us examine how we would normalize the concept

[ AND WellRoundedCo HighTechCo ].

First, we would expand the definitions of WellRoundedCo and HighTechCo , and then Techie , yielding this:

[ AND [ AND Company

[ ALL

:Manager

[ AND B-SchoolGrad

[ EXISTS 1 :TechnicalDegree ]]]]

[ AND Company

[ FILLS :Exchange nasdaq ]

[ ALL

:Manager [ EXISTS 2 :TechnicalDegree

]]]]

Next, we flatten the AND operators at the top level and then combine the ALL operators over :Manager :

[ AND Company

[ ALL :Manager [ AND

B-SchoolGrad

[ EXISTS

1 :TechnicalDegree ]

[ EXISTS 2 :TechnicalDegree

]]]

Company

[ FILLS :Exchange nasdaq ]]

Finally, we remove the redundant Company concept and combine the EXISTS operators over :TechnicalDegree , yielding the following:

[ AND Company

]]]

[ ALL :Manager [ AND B-SchoolGrad [ EXISTS 2 :TechnicalDegree [ FILLS :Exchange nasdaq ]]

This is the concept of a company listed on the NASDAQ exchange whose managers are business school graduates with at least two technical degrees.

## 9.4.3 Structure Matching

In order to compute whether KB | = ( d /subsetsqequal e ), we need to compare the normalized versions of d and e . The idea behind structure-matching is that for d to be subsumed by e , the normalized d must account for each component of the normalized e in some way. For example, if e contains the component [ ALL r e ′ ], then d must contain some [ ALL r d ′ ], where d ′ is subsumed by e ′ . The full procedure for structure matching is shown in Figure 9.1.

To illustrate briefly the structure-matching algorithm, consider the following normalized concept:

[ AND Company

[ ALL :Manager B-SchoolGrad ]

[ EXISTS 1 :Exchange

]]

## input: Two normalized concepts d and e where

d is [ AND d 1 . . . dm ] and e is [ AND e 1 . . . em ′ ]

output: YES or NO , according to whether KB | = ( d /subsetsqequal e )

Return YES iff for each component ej , for 1 ≤ j ≤ m ′ , there exists a component di where 1 ≤ i ≤ m , such that di matches ej , as follows:

1. if ej is an atomic concept, then di must be identical to ej ;
2. if ej is of the form [ FILLS r c ], then di must be identical to it;
3. if ej is of the form [ EXISTS n r ], then the corresponding di must be of the form [ EXISTS n ′ r ], for some n ′ ≥ n ; in the case where n = 1, the matching di can be of the form [ FILLS r c ], for any constant c ;
4. if ej is of the form [ ALL r e ′ ], then the corresponding di must be of the form [ ALL r d ′ ], where recursively d ′ is subsumed by e ′ .

## ■ FIGURE 9.1

A Procedure for Structure Matching

This is the concept of a company listed on some stock exchange whose managers are business school graduates. This concept (call it d ) can be seen to subsume the concept that resulted from the normalization example in the previous section (call it d ′ ) by looking at each of the three components of d and seeing that there exists in d ′ a matching component:

- ■ Company is an atomic concept that appears as a component of d ′ ;
- ■ for the ALL component of d , whose restriction is B-SchoolGrad , there is an ALL component of d ′ such that the restriction on that ALL component is subsumed by B-SchoolGrad (namely, the conjunction [ AND B-SchoolGrad [ EXISTS 2 :TechnicalDegree ]]).
- ■ for the [ EXISTS 1 :Exchange ] component of d , there is a corresponding FILLS component of d ′ .

## 9.4.4 The Correctness of the Subsumption Computation

We conclude our discussion of subsumption by claiming correctness for the procedure presented here: KB | = ( d /subsetsqequal e ) (according to the definition in terms of interpretations) if and only if d normalizes to some d ′ , e normalizes to some e ′ , and for every component of e ′ there is a corresponding matching component of d ′ as in the procedure of Figure 9.1. We will not present a full proof, because it is quite involved, but merely sketch the argument.

The first observation is that given a KB in the simplified form discussed in Section 9.4.1, every concept can be put into normal form, and moreover, each step of the normalization preserves concept equivalence. Once the concepts have been put into normal form, the KB itself is no longer needed. It follows that KB | = ( d /subsetsqequal e ) if and only if ( d ′ /subsetsqequal e ′ ) is valid.

The final part of the proof is the trickiest. We must show that if the procedure returns NO , then ( d ′ /subsetsqequal e ′ ) is not valid. To do so, we need to construct an interpretation where for some x ∈ D , x ∈ I [ d ′ ] but x /negationslash∈ I [ e ′ ] .

The next part of the proof is to show that if the procedure returns YES given d ′ and e ′ , then ( d ′ /subsetsqequal e ′ ) is valid. So suppose that each component of e ′ has a corresponding component in d ′ . To show subsumption, imagine that we have some interpretation /Ifractur = 〈 D , I 〉 and some x ∈ D such that x ∈ I [ d ′ ] , and therefore in all of its components, di . To prove that x ∈ I [ e ′ ] (and consequently that d ′ is subsumed by e ′ ), we look at each of the components ej of e ′ and note that x ∈ I [ ej ] for each ej because it has a matching component di in d ′ and x ∈ I [ di ] .

Here is how to do so in the simplest case where there are no EXISTS concepts involved. Let the domain D be the set of all constants together with the set of role chains, defined to be all sequences of roles (including the empty sequence). Then, for every constant c , let I [ c ] be c ; for every atomic concept a , let I [ a ] be all constants and all role chains σ where σ = r 1 · · · r k for some k ≥ 0 and such that d ′ is of the form

<!-- formula-not-decoded -->

finally, for every role r , let I [ r ] be every pair of constants, together with every pair ( σ , σ · r ) where σ is a role chain, together with every pair ( σ , c ) where c is a constant, σ = r 1 · · · r k where k ≥ 0, and such that d ′ is of the form

<!-- formula-not-decoded -->

Assuming the procedure returns NO , it can be shown for this interpretation that the empty role chain is in the extension of d ′ , but not in the extension of e ′ , and consequently that d ′ does not subsume e ′ . We omit all further details.

## 9.4.5 Computing Satisfaction

Computing whether an individual denoted by a constant satisfies a concept is very similar to computing subsumption between two concepts. The main difference is that we need to take the → sentences in the KB into account. In general, we wish to determine whether or not KB | = ( b → e ), where b is a constant and e is a concept. For example, if we have a KB that contains ( b → d ) and where KB | = ( d /subsetsqequal e ), then we clearly have a case

where KB | = ( b → e ). This suggests that we should collect together all sentences of the form ( b → di ) in the KB, and answer YES when the concept [ AND d 1 . . . dn ] is subsumed by e . However, this would miss some necessary inferences. For example, suppose we have a KB that contains

```
joe → Person canCorp → [ AND Company [ ALL :Manager Canadian ] [ FILLS :Manager joe ]]
```

It is not hard to see that KB | = ( joe → Canadian ), even though the → sentence in the KB about joe does not lead us to this conclusion. In general, to find out if an individual satisfies a description, we will need to propagate the information implied by what we know about other individuals (either named by constants or unnamed fillers of roles) before checking for subsumption.

This can be done with a form of forward chaining, similar to how we dealt with entailment for Horn clauses. Assuming for the moment that there are no EXISTS terms in any concept, we can use the following procedure:

1. Construct a list S of pairs ( b , d ), where b is any constant mentioned in the KB and d is the normalized version of the AND of all concepts d ′ such that ( b → d ′ ) is in the KB.
2. Try to find two constants, b 1 and b 2, such that ( b 1, d 1) and ( b 2, d 2) are in S and where for some role r , [ FILLS r b 2 ] and [ ALL r e ] are both components of d 1, but it is not the case that KB | = ( d 2 /subsetsqequal e ).
3. If no such pair of constants can be found, exit. Otherwise, replace the pair ( b 2, d 2) in S by ( b 2, d ′ 2 ), where d ′ 2 is the normalized version of [ AND d 2 e ] , and then go to step 2.

This procedure has the effect of computing for each constant b the most specific concept d such that KB | = ( b → d ). Once it has been run, to test whether or not KB | = ( b → e ), we need only test whether or not KB | = ( d /subsetsqequal e ). Observe that the forward chaining will terminate in time that is polynomial in the size of the KB, because, at the very worst, for each constant b wewill end up with a pair ( b , d ) where d is the AND of every component mentioned in the KB, after which no further propagation will be possible.

To handle terms of the form [ EXISTS 1 r ], a similar idea can be used. Instead of having pairs ( b , d ) in S , we allow pairs ( b · σ , d ), where σ is a role chain (as in the previous subsection). Intuitively, b · r 1 · r 2 can be understood as an individual that is an r 2 of an r 1 of b (perhaps unnamed). When σ is empty, this corresponds to b itself. We then extend

the forward chaining procedure to these new terms by inserting some additional steps in the procedure just before the end, as follows:

- ■ Try to find a constant b , a role chain σ (possibly empty), and a role r , such that ( b · σ , d 1) is in S and some ( b · σ · r , d 2) is in S (or if no such pair exists, take d 2 to be Thing ), and where [ EXISTS 1 r ] and [ ALL r e ] are both components of d 1, but it is not the case that KB | = ( d 2 /subsetsqequal e ).
- ■ If these can be found, remove the pair ( b · σ · r , d 2) from S (if applicable), and add the pair ( b · σ · r , d ′ 2 ) where d ′ 2 is the normalized version of [ AND d 2 e ] . Repeat.

This extends the propagation procedure to anonymous individuals: We start with some property of the individual b · σ and conclude something new about the individual b · σ · r . Eventually, this can lead us to conclude something new about a named individual. For example, it would allow us to conclude correctly that ( marianne → Scandinavian ), assuming we have the following in the KB:

<!-- formula-not-decoded -->

If we did not allow this propagation, the original procedure would not draw the conclusion about Marianne, because there is no constant in the KB corresponding to a child of Ellen.

Finally, to handle terms of the form [ EXISTS n r ] where n &gt; 1, we observe that it is not necessary to create n different anonymous individuals, because they would all get exactly the same properties in the forward chaining. So the more general case is handled the same as when n = 1.

## 9.5 TAXONOMIES AND CLASSIFICATION

In practice, there are a small number of key questions that would typically be asked of a description logic KB. Because these KBs resemble databases, where the concepts correspond roughly to elements of a schema and constants correspond to records, it is common to ask for all of the instances of a concept:

given some query concept, q , find all c in KB such that KB | = ( c → q ).

On the other hand, because these KBs resemble frame systems in some ways, it is common to ask for all of the known categories that an

individual satisfies, in order, for example, to trigger procedures associated with those classes:

given a constant c , find all atomic concepts a such that KB | = ( c → a ).

While the logic and computational methods we have presented so far are adequate for finding the answers to these questions, a naïve approach might consider doing a full scan of the KB, requiring time that grows linearly with the number of sentences in the KB. However, one of the key reasons for using a description logic in the first place is to exploit the fact that concepts are naturally thought of as organized hierarchically, with the most general ones at the top and the more specialized ones further down. In this section, we will consider a special treelike data structure that we call a taxonomy for representing sentences in a description logic KB. This taxonomy will allow us to answer queries like the above much more efficiently, requiring time that in many cases grows linearly with the depth of the taxonomy, rather than its size . The net result: It becomes practical to consider extremely large knowledge bases, with thousands or even millions of concepts and constants.

## 9.5.1 A Taxonomy of Atomic Concepts and Constants

The key observation is that subsumption is a partial order, and a taxonomy naturally falls out of any given set of concepts. Assume that a 1, . . . , an are all the atomic concepts that occur on the left-hand sides of . = or /subsetsqequal sentences in KB. The resultant taxonomy will have nodes for each of the ai and edges from ai up to aj , whenever ai /subsetsqequal aj and there is no distinct ak such that ai /subsetsqequal ak /subsetsqequal aj . This will produce a directed acyclic graph. The graph will have no redundant links in it, and the transitivity of the links will capture all of the subsumption relationships implied by the declarations defining ai . If we add to this the requirement that each constant c in KB be linked only to the most specific atomic concepts ai such that KB | = ( c → ai ), we have a hierarchical representation of KB that makes our key questions easier to answer. 8

Once we have a taxonomy of concepts corresponding to some KB, we can consider adding a sentence to the KB for some new atomic concept or constant. This will involve creating some links from the new concept or constant to existing ones in the taxonomy, and perhaps redirecting some existing links. This process is called classification . Because classification itself exploits the structure of the taxonomy, the process can be done efficiently. Furthermore, we can think of building the entire taxonomy by

8 We assume that with each node in the taxonomy we also store the concept making up the right-hand side of the sentence it appeared in.

classification: We start with a single concept Thing in the taxonomy, and then add new atomic concepts and constants to it incrementally.

## 9.5.2 Computing Classification

We begin by considering how to add a sentence ( anew . = d ) to a taxonomy where anew is an atomic concept not appearing anywhere in the KB and d is any concept:

1. We first calculate S , the most specific subsumers of d , that is, the set of atomic concepts a in the taxonomy such that KB | = ( d /subsetsqequal a ), but such that there is no a ′ other than a such that KB | = ( d /subsetsqequal a ′ ) and KB | = ( a ′ /subsetsqequal a ). We will see how to do this efficiently in a moment.
2. We next calculate G , the most general subsumees of d , that is, the set of atomic concepts a in the taxonomy such that KB | = ( a /subsetsqequal d ), but such that there is no a ′ other than a such that KB | = ( a ′ /subsetsqequal d ) and KB | = ( a /subsetsqequal a ′ ). We will also see how to do this efficiently.
3. If there is a concept a in S ∩ G , then the new concept anew is already present in the taxonomy under a different name (namely, a ), and no action is necessary.
4. Otherwise, if there are any links from concepts in G up to concepts in S , we remove them, because we will be putting anew between the two groups.
5. We add links from anew up to each concept in S , and links from each concept in G up to anew .
6. Finally, we handle constants: We calculate C , the set of constants c in the taxonomy such that for every a ∈ S , KB | = ( c → a ), but such that there is no a ′ ∈ G such that KB | = ( c → a ′ ). (This is done by doing intersections and set differences on the sets of constants below concepts in the obvious way.) Then, for each c ∈ C , we test if KB | = ( c → d ), and if so, we remove the links from c to the concepts in S and add a single link from c to anew .

To add a sentence ( anew /subsetsqequal d ) to a taxonomy, the procedure is similar, but simpler. Because anew is a new primitive, there will be no concepts or constants below it in the taxonomy. So we need only link anew to the most specific subsumers of d . Similarly, to add a sentence ( cnew → d ), we again link cnew to the most specific subsumers of d .

Now, to calculate the most specific subsumers of a concept d , we begin at the very top of the taxonomy with the set { Thing } as our first S . Assume we have a list S of subsumers of d . Suppose that some a ∈ S

■

has at least one child a ′ immediately below it in the taxonomy such that KB | = ( d /subsetsqequal a ′ ). Then we remove a from S and replace it with all those children a ′ . We keep doing this until no element of S has a child that subsumes d .

Observe that if we have an atomic concept a ′ below a ∈ S that does not subsume d , then we will not use any other concept below this a ′ during the classification. If a ′ is high enough in the taxonomy, such as just below Thing , an entire subtree can be safely ignored. This is the sense in which the structure of the taxonomy allows us to do classification efficiently even for very large knowledge bases.

Finally, to calculate the most general subsumees G of a concept d , we start with the most specific subsumers S as our first G . Because d is subsumed by the elements of S , we know that any concept that is below d will be below the elements of S as well. Again, other distant parts of the taxonomy will not be used. Suppose that for some a ∈ G it is not the case that KB | = ( a /subsetsqequal d ). Then we remove a from G and replace it with all the children of a (or simply delete a , if it has no children). We keep doing this, working our way down the taxonomy, until every element of G is subsumed by d . Finally, we repeatedly delete any a ∈ G that has a parent that is also subsumed by d .

Following this procedure, Figure 9.2 shows how a new concept, Surgeon , defined by the sentence ( Surgeon . = [ AND Doctor [ FILLS :Specialty surgery ]]), can be classified, given a taxonomy that already includes appropriate

<!-- image -->

FIGURE 9.2

definitions for concepts like Doctor , AmericanSpecialist , and so on. First, we calculate the most specific subsumers of Surgeon , S . We start with S = { Thing }. Assume that none of the direct subsumees of Thing except for Doctor subsume Surgeon . Given that, and the fact that ( Surgeon /subsetsqequal Doctor ), we replace Thing in the set S by Doctor . The concept Specialist is immediately below Doctor , and ( Surgeon /subsetsqequal Specialist ), so we then replace Doctor in S with Specialist . Finally, we see that no child of Specialist subsumes Surgeon (i.e., not all surgeons are American specialists), so we have computed the set of most specific subsumers, S = { Specialist }.

Now we turn our attention to the most general subsumees. We start with G = S = { Specialist }. It is not the case that ( Specialist /subsetsqequal Surgeon ), so we replace Specialist in G with its one child in the taxonomy; now G = { AmericanSpecialist }. Similarly, it is not the case that ( AmericanSpecialist /subsetsqequal Surgeon ), so we replace that concept in G with its children, resulting in G = { AmericanDermatologySpecialist , AmericanSurgerySpecialist }. Then, since AmericanDermatologySpecialist is not subsumed by Surgeon , and that concept has no children, it is deleted from G . Finally, we see that it is the case that ( AmericanSurgerySpecialist /subsetsqequal Surgeon ), and we are done, with G = { AmericanSurgerySpecialist }. As a result of this classification process, the new concept, Surgeon , is placed between the two concepts Specialist and AmericanSurgerySpecialist .

## 9.5.3 Answering the Questions

If we construct in this manner a taxonomy corresponding to a knowledge base, we are in a position to answer the key description logic questions quite easily. To find all of the constants that satisfy a query concept, q , we simply classify q and then collect all constants at the fringe of the tree below q . This would involve a simple tree walk in only the part of the taxonomy subtended by q . Similarly, to find all atomic concepts that are satisfied by a constant c , we start at c and walk up the tree, collecting all concept nodes that can be reached by following the links representing subsumption.

## 9.5.4 Taxonomies versus Frame Hierarchies

The taxonomies we derive by classification in a description logic KB look a lot like the hierarchies of frames we encountered in the preceding chapter. In the case of frames, the KB designer could create the hierarchy in any arbitrary way desired, simply by adding whatever :IS-A and :INSTANCE-OF slot-fillers seemed appropriate. However, with DLs the logic of concepts dictates what each concept means, as well as what must be above or below it in the resulting taxonomy. As a result, we cannot just throw labeled nodes together in a hierarchy or arbitrarily change a taxonomy-we must honor the relationships implicit in the structures

of the concepts. A concept of the form [ AND Fish [ FILLS :Size large ]…] must appear in a taxonomy below Fish , even if we originally (perhaps mistakenly) constructed it to be the referent of Whale . If we at some point realized that that was an inaccurate rendition of Whale , what would have to be changed is the association of the symbol Whale with the expression, changing it to perhaps [ AND Mammal [ FILLS :Size large ]…]. But the compound concept with Fish in it could not possibly go anywhere in the taxonomy but under Fish .

## 9.5.5 Inheritance and Propagation

Recall that in our frames chapter (Chapter 8) we introduced the notion of inheritance , whereby individual frames were taken to have values (and attached procedures) represented in parent frames somewhere up the generalization hierarchy. The same phenomenon can be seen here with description logic taxonomies: A constant in the taxonomy should be taken as having all properties (as expressed by ALL , FILLS , and EXISTS ) that appear both on it locally (as part of the right-hand side of the sentence where it was first introduced) and on any parent concept further up the taxonomy.

Inheritance here tends to be much simpler than inheritance found in most frame systems, because it is strict : There are no exceptions permitted by the logic of the concept-forming operators. It is important to note, though, that these inferences are sanctioned by the logic, and issues of how to compute them using the taxonomy are purely implementation considerations. We will return to a much richer notion of inheritance in the next chapter.

Another important inference in practical description logic systems involves the propagation of properties to an individual caused by an assertion. We are imagining, in other words, that we can add a sentence ( c → d ) to the KB even if we had already previously classified c . This can then cause other constants to be reclassified. For example, suppose we introduce Lauren with the sentence ( lauren → [ FILLS :Child rebecca ] ), and we define ParentOfDocs by

( ParentOfDocs . = [ ALL :Child Doctor ]).

Then, as soon as it is asserted that ( lauren → ParentOfDocs ), we are forced to conclude that Rebecca is a doctor. (This is what would happen with the forward-chaining procedure of Section 9.4.5.) If it were also the case that ( rebecca → Woman ), and we had the atomic concept FemaleDoc defined as [ AND Woman Doctor ], then the assertion about Lauren should result in Rebecca being reclassified as a FemaleDoc .

This kind of cascaded inference is interesting in applications where membership in classes is monitored and changes in class membership

are considered significant (e.g., imagine we are monitoring the stock market and have concepts representing stocks whose values are changing in significant ways). It is also reminiscent of the kind of cascaded computation we saw with frame systems, except that here again the computations are dictated by the logic.

## 9.6 BEYOND THE BASICS

In this final section, we examine briefly how we can move beyond the simple picture of description logics presented so far.

## 9.6.1 Extensions to the Language

First, we consider some extensions to DL that would make it more useful. Each of the extensions ends up having serious consequences for computing subsumption or satisfaction. In many cases, it is no longer possible to use normalization and structure matching to do the job; in some cases, subsumption can even be shown to be undecidable. 9

Bounds on the Number of Role Fillers The DL construct EXISTS is used to say that a role has a minimum number of fillers. We can think of the dual operator AT-MOST where [ AT-MOST n r ] describes individuals related by role r to at most n individuals. This seemingly small addition to DL in fact allows a wide range of new inferences. First of all, we can have descriptions like

## [ AND [ EXISTS 4 r ] [ AT-MOST 3 r ]],

whichare inconsistent in that their extension is guaranteed to be the empty set. Moreover, a simple concept like [ ALL r d ] now subsumes one like

<!-- formula-not-decoded -->

even though there is no obvious structure to match.

We should also note that as soon as inconsistency is allowed into the language, computation gets complex. Besides the difficulties with structure matching just noted, normalization also suffers. For example, if we have found d to be inconsistent, then although [ ALL r d ] is not inconsistent by itself, the result of conjoining it with [ EXISTS 1 r ] is inconsistent, and this would need to be detected during normalization.

9 We will revisit this important issue in detail in Chapter 16.

Sets of Individuals Another important construct would package up a set of individuals into a set concept, which could then be used, for example, in restricting the values of roles. [ ONE-OF c 1 c 2 . . . cn ] would be a concept that could only be satisfied by the ci . In an ALL restriction, we might find such a set:

## [ ALL :BandMember [ ONE-OF john paul george ringo ]]

would represent the concept of something whose band members could only be taken from the specified set. Note that such a combination would have consequences for the cardinality of the :BandMember role, implying [ AT-MOST 4 :BandMember ], although it would imply nothing about the minimum number of band members.

Relating the Roles While we have discussed classes of objects with internal structure (via their roles), we have ignored a key ingredient of complex terms-how the role fillers actually interrelate. A simple case of this is when fillers for two roles are required to be identical. Consider a construct [ SAME-AS r 1 r 2], which equates the fillers of roles r 1 and r 2. [ AND Company [ SAME-AS :CEO :President ]] would thus mean a company whose CEO was identical to its president. Despite its apparent simplicity, without some restrictions, SAME-AS makes subsumption difficult to compute (even undecidable, with the right other constructs). This is especially true if we allow a very natural extension to the SAME-AS constructallowing it to take as arguments chains of roles, rather than single roles. In that case, [ SAME-AS ( :Mother :Sister )( :Father :Partner :Lawyer )] would represent something whose mother's sister is its father's partner's lawyer. Computation can be simplified by restricting SAME-AS to chains of 'features' or 'attributes'-roles that have exactly one filler.

Qualified Number Restrictions Another natural extension to DL is what has been called a 'qualified number restriction.' [ EXISTS n r d ] would allow us to represent something that is r -related to n individuals who are also instances of d . For example, [ EXISTS 2 :Child Female ] would represent someone with at least two daughters. This is a very natural and useful construct, but as we will explore in detail in Chapter 16, it causes surprising computational difficulties, even if the rest of the language is kept very simple.

Complex Roles So far we have taken roles to be primitive atomic constructs. It is plausible to consider a logic of roles reminiscent of the logic of concepts. For example, some description logics have roleforming operators that construct conjunctive roles (much like AND over concepts). This would imply a role taxonomy akin to the concept taxonomy. Another extension that has been explored is that of role inverses .

If we have introduced a role like :Parent , it is quite natural to think of introducing :Child to be defined as its inverse.

Rules In DL , there is no way to assert that all instances of one concept are also instances of another. Consider, for example, the concept of a red Bordeaux wine, which we might define as follows:

( RedBordeauxWine . = [ AND Wine

[ FILLS

:Color red ]

[ FILLS :Region bordeaux

]])

We might also have the following concept:

( DryRedBordeauxWine . = [ AND Wine

[ FILLS

:Color red ]

[ FILLS

:Region bordeaux ]

[ FILLS

:SugarContent dry ]])

These two concepts are clearly not equivalent. But suppose that we want to assert that all red Bordeaux wines are in fact dry. If we were to try to do this by using the second concept as the definition of RedBordeauxWine , we would be saying in effect that red Bordeaux wines are dry by definition . In this case, the status of the first concept would be unclear: Should the subsumption relation be changed somehow so that the two concepts end up being equivalent? To avoid this difficulty, we can keep the original definition of RedBordeauxWine , but extend DL with a simple form of rules , which capture universal assertions. A rule will have an atomic concept as its antecedent and an arbitrary concept as its consequent:

## ( if RedBordeauxWine then [ FILLS :SugarContent dry ])

Rules of this sort give us a new and quite useful form of propagation: A constant gets classified, then inherits rules from concepts that it satisfies, which then are applied and yield new properties for the constant (and possibly other constants), which can then cause a new round of classification. This is reminiscent of the triggering of IF-ADDED procedures in frame systems, except that the classification is done automatically.

## 9.6.2 Applications of Description Logics

Wenowturnourattentiontohowdescriptionlogicsystemscanbeutilized in practical applications.

Assertion and Query One mode of use is the exploration of the consequences of axiomatizing a domain by describing it in a concept hierarchy.

In this scenario, we generate a taxonomy of useful general categories and then describe individuals in terms of those categories. The system then classifies the individuals according to the general scheme and propagates to related individuals any new properties that they should accrue. We might then ask if a given individual satisfies a certain concept, or we might ask for the entire set of individuals satisfying a concept.

This would be appealing in a situation where a catalogue of products was described in terms of a complex domain model. The system may be able to determine that a product falls into some categories unanticipated by the user.

Another situation in which this style of interaction is important involves configuration of complex structured items. Asserting that a certain board goes in a certain slot of a computer hardware assembly could cause the propagation of constraints to other boards, power supplies, software, and so on. The domain theory then acts as a kind of object-oriented constraint propagator. One could also ask questions about properties of an incrementally evolving configuration, or even 'what if' questions.

Contradiction Detection in Configuration Configuration-style applications can also make good use of contradiction-detection facilities for those DLs that have enough power to express them. In particular, as an incremental picture of the configured assembly evolves, it is useful to detect when a proposed part or subassembly violates some constraint expressed in the knowledge base. This keeps us from making invalid configurations. It is also possible to design explanation mechanisms so that the reasons for the violation can be outlined to the user.

Classification and Contradiction Detection in Knowledge Acquisition In a similar way, some of the inferential properties of a description logic system can be used as partial validation during knowledge acquisition. As we add more concepts or constants to a DL knowledge base, a DL system will notice if any inconsistencies are introduced. This can alert us to mistakes. Because of its classification property, a DL can make us aware of certain failures of domain modeling in a way that frame systems cannot, for example, the unintended merger of two concepts that look different on the surface but mutually subsume one another, or the unintended classification of a new item below one that the user had not expected.

Assertion and Classification in Monitoring Scenarios In some applications, it is normal to build the description of an individual incrementally over time. This might be the case in a diagnosis scenario, where information about a suspected fault is gathered in pieces, or in a situation with a hardware device sending a stream of status and error reports. Such an incremental setting leads one to expect the refinement

of classifications of individuals over time. If we are on the lookout for members of certain classes (e.g., Class1CriticalError ), we can alert a user when new members for those classes are generated by new data. We can also imagine actions (external procedures) being triggered automatically when such class members are found. Although this begins to sound like the sort of operation done with a procedural system, in the case of a DL the detection of interesting situations is handled automatically once the situations are described as concepts.

Working Memory for a Production System This scenario is somewhat reminiscent of a common use of production systems; in situations where the description logic language is expressive enough, a DL could in fact be used entirely to take the place of a production system. In other cases, it may be useful to preserve the power and style of a production system, but a DL might provide some very useful added value. In particular, if the domain of interest has a natural object-oriented, hierarchical structure, as so many do, a true picture of the domain can only be achieved in a pure production system if there are explicit rules capturing the inheritance relationships, part-whole relationships, and so on. An alternative would be to use a DL as the working memory. The DL would encode the hierarchical domain theory and take care of classification and inheritance automatically. The production system could then restrict its attention to complex pattern detection and actionwhere it belongs-with its rules represented at just the right, natural level (the antecedents could refer to classes at any level of a DL generalization hierarchy), avoiding any ad hoc attempts to encode inheritance or classification procedurally.

Using Concepts as Queries and Access to Databases It is possible to think of a concept as a query asking for all of its instances. Imagine we have 'raw' data stored in a relational database system. We can then develop an object-oriented model of the world in our DL and specify a mapping from that model to the schema used in the conventional database management system (DBMS). This would then allow us to ask questions of a relational database mediated by an object-oriented domain model. One could implement such a hybrid system either by preclassifying in the KB all objects from the DB and using classification of a DL query to find answers, or leaving the data in the DB and dynamically translating a DL query into a DB query language like SQL.

## 9.7 BIBLIOGRAPHIC NOTES

Description logics grew out of research in the 1970s and 1980s driven by interest in overcoming representational and semantic difficulties in

'semantic network' and frame languages (see the notes for Chapter 10 and Chapter 8). The original work was done in the context of a knowledge representation system called KL-ONE [41, 49]. An important development in this line of work was the differentiation between 'terminological' information, which captured definitions and relations among concepts, and 'assertional' information, which captured information about individuals in the domain [45]. The first system to make this distinction explicit was KRYPTON [51, 52]. KANDOR [316] was a related, but more compact version (see also [317]). Besides being useful in certain types of information retrieval tasks [318], KANDOR helped start thinking in the emerging description logic community about the value of expressively limited representation systems, as we will discuss in detail in Chapter 16.

The recent Description Logic Handbook [18] is an excellent comprehensive resource for information on all aspects of this kind of representation system, including interesting extensions to the basic framework.

While subsumption was originally most often computed structurally in the way presented here, most modern systems use a tableau-style computation regime [18]. A good account of the original notion of classification is provided by Schmolze and Lipkis [368].

For examples of possible applications of description logics, see Baader et al. [17] and Wright et al. [434]. [44] looks at the potential of database access mediated by a DL-based object-oriented view mechanism. Brachman et al. [53] discuss how the implementation and deployment of the CLASSIC system [36] influenced the theory underlying it (and vice versa). Recent work on OWL [191], which provides knowledge-structuring primitives that can be used to build ontologies for the Semantic Web [27], is based on description logics.
