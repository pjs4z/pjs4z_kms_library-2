# Knowiedge Representation and Reasoning

## RESOLUTION

In Chapter 3, we examined how FOL could be used to represent knowledge about a simple application domain. We also showed how logical reasoning could be used to discover facts that were only implicit in a given knowledge base. All of our deductive reasoning, however, was done by hand, and relatively informally. In this chapter, we will examine in detail how to automate a deductive reasoning procedure.

At the knowledge level, the specification for an idealized deductive procedure is clear: Given a knowledge base KB and a sentence α , we would like a procedure that can determine whether or not KB | = α ; also, if β [ x 1, . . . , xn ] is a formula with free variables among the xi , we want a procedure that can find terms ti , if they exist, such that KB | = β [ t 1, . . . , tn ] . Of course, as discussed in Chapter 1, this is idealized; no computational procedure can fully satisfy this specification. What we are really after, in the end, is a procedure that does deductive reasoning in as sound and complete a manner as possible, and in a language as close as possible to that of full FOL.

One observation about this specification is that if we take the KB to be a finite set of sentences { α 1, . . . , α n } , there are several equivalent ways of formulating the deductive reasoning task:

```
KB | = α iff | = [ ( α 1 ∧··· ∧ α n ) ⊃ α ] iff KB ∪ {¬ α } is not satisfiable iff KB ∪ {¬ α } | = ¬ TRUE
```

where TRUE is any valid sentence, such as ∀ x ( x = x ). What this means is that if we have a procedure for testing the validity of sentences, or

for testing the satisfiability of sentences, or for determining whether or not ¬ TRUE is entailed, then that procedure can also be used to find the entailments of a finite KB. This is significant, because the Resolution procedure that we will consider in this chapter is in fact a procedure for determining whether certain sets of formulas are satisfiable.

In the next section, we begin by looking at a propositional version of Resolution, the clausal representation it depends on, and how it can be used to compute entailments. In Section 4.2, we generalize this account to deal with variables and quantifiers, and show how special answer predicates can be used to find bindings for variables in queries. Finally, in Section 4.3, we review the computational difficulties inherent in Resolution, and show some of the refinements to Resolution that are used in practice to deal with them.

## 4.1 THE PROPOSITIONAL CASE

The reasoning procedure we will consider in this chapter works on logical formulas in a special restricted form. It is not hard to see that every formula α of propositional logic can be converted into another formula α ′ such that | = ( α ≡ α ′ ), and where α ′ is a conjunction of disjunctions of literals , where a literal is either an atom or its negation. We say that α and α ′ are logically equivalent , and that α ′ is in conjunctive normal form , or CNF. In the propositional case, CNF formulas look like this: 1

<!-- formula-not-decoded -->

The procedure to convert any propositional formula to CNF is as follows:

1. eliminate ⊃ and ≡ , using the fact that these are abbreviations for formulas using only ∧ , ∨ , and ¬ ;
2. move ¬ inward so that it appears only in front of an atom, using the following equivalences:

<!-- formula-not-decoded -->

3. distribute ∧ over ∨ , using the following equivalences:

<!-- formula-not-decoded -->

1 In this chapter, to be consistent with common practice, we use lowercase letters for propositional symbols.

4. collect terms, using the following equivalences:

<!-- formula-not-decoded -->

The result of this procedure is a logically equivalent CNF formula (which can be exponentially larger than the original formula). 2 For example, for (( p ⊃ q ) ⊃ r ), by applying rule (1), we get ( ¬ ( ¬ p ∨ q ) ∨ r ); applying rule (2), we then get (( p ∧¬ q ) ∨ r ); and with rule (3), we get (( p ∨ r ) ∧ ( ¬ q ∨ r )), which is in CNF. In this chapter, we will mainly deal with formulas in CNF.

It is convenient to use a shorthand representation for CNF. A clausal formula is a finite set of clauses , where a clause is a finite set of literals. The interpretation of clausal formulas is precisely as formulas in CNF: A clausal formula is understood as the conjunction of its clauses, where each clause is understood as the disjunction of its literals, and literals are understood normally. In representing clauses here, we will use the following notation:

- ■ if ρ is a literal then ρ is its complement , defined by p = ¬ p and ¬ p = p , for any atom p ;
- ■ while we will always use the normal set notation involving '{' and '}' for clausal formulas (which are sets of clauses), we will sometimes use '[' and ']' as the delimiters for clauses (which are sets of literals) when we want to emphasize the difference between clauses and clausal formulas.

For example, [ p , ¬ q , r ] is the clause consisting of three literals, and understood as the disjunction ( p ∨ ¬ q ∨ r ), while {[ p , ¬ q , r ] , [ q ]} is the clausal formula consisting of two clauses, and understood as (( p ∨ ¬ q ∨ r ) ∧ q ). A clause like [¬ p ] with a single literal is called a unit clause .

Note that the empty clausal formula {} is not the same as {[]} , the formula containing just the empty clause. The empty clause [] is understood as a representation of ¬ TRUE (the disjunction of no possibilities), and so {[]} also stands for ¬ TRUE. However, the empty clausal formula {} (the conjunction of no constraints) is a representation of TRUE.

For convenience, we will move freely back and forth between ordinary formulas in CNF and their representations as sets of clauses.

Putting the comments made at the start of the chapter together with what we have seen about CNF, it is the case that as far as deductive

2 An analogous procedure also exists to convert a formula into a disjunction of conjunctions of literals, which is called disjunctive normal form , or DNF.

reasoning is concerned, to determine whether or not KB | = α it will be sufficient to do the following:

1. put the sentences in KB and ¬ α into CNF;
2. determine whether or not the resulting set of clauses is satisfiable.

In other words, any question about entailment can be reduced to a question about the satisfiability of a set of clauses.

## 4.1.1 Resolution Derivations

To discuss reasoning at the symbol level, it is common to posit what are called rules of inference , which are statements of what formulas can be inferred from other formulas. Here, we use a single rule of inference called (binary) Resolution:

Given a clause of the form c 1 ∪ { ρ } containing some literal ρ , and a clause of the form c 2 ∪ { ρ } containing the complement of ρ , infer the clause c 1 ∪ c 2 consisting of those literals in the first clause other than ρ and those in the second other than ρ . 3

We say in this case that c 1 ∪ c 2 is a resolvent of the two input clauses with respect to ρ . For example, from clauses [ w , p , q ] and [ s , w , ¬ p ] , we have the clause [ w , s , q ] as a resolvent with respect to p . The clauses [ p , q ] and [¬ p , ¬ q ] have two resolvents: [ q , ¬ q ] with respect to p , and [ p , ¬ p ] with respect to q . Note that [] is not a resolvent of these two clauses. The only way to get the empty clause is to resolve two complementary unit clauses like [¬ p ] and [ p ] .

Why do we care about Resolution derivations? The main point is that this purely symbol-level operation on finite sets of literals has a direct connection to knowledge-level logical interpretations.

A Resolution derivation of a clause c from a set of clauses S is a sequence of clauses c 1, . . . , cn , where the last clause, cn , is c , and where each ci is either an element of S or a resolvent of two earlier clauses in the derivation. We write S /turnstileleft c if there is a derivation of c from S .

Observe first of all that a resolvent is always entailed by the two input clauses. Suppose we have two clauses c 1 ∪ { p } and c 2 ∪ {¬ p } . We claim that

<!-- formula-not-decoded -->

To see why, let /Ifractur be any interpretation, and suppose that /Ifractur | = c 1 ∪ { p } and /Ifractur | = c 2 ∪ {¬ p } . There are two cases: If /Ifractur | = p , then /Ifractur /negationslash| = ¬ p , but since

3 Either c 1 or c 2 or both can be empty. In the case that c 1 is empty, c 1 ∪ { ρ } would be the unit clause [ ρ ] .

/Ifractur | = c 2 ∪ {¬ p } , it must be the case that /Ifractur | = c 2, and so /Ifractur | = c 1 ∪ c 2; similarly, if /Ifractur /negationslash| = p , then since /Ifractur | = c 1 ∪ { p } , it must be the case that /Ifractur | = c 1, and so again /Ifractur | = c 1 ∪ c 2. Either way, it is the case that /Ifractur | = c 1 ∪ c 2.

We can extend this argument to prove that any clause derivable by Resolution from S is entailed by S , that is, if S /turnstileleft c , then S | = c . We show by induction on the length of the derivation that for every ci , S | = ci : This is clearly true if ci ∈ S , and otherwise, ci is a resolvent of two earlier clauses, and so is entailed by them, as argued, and hence by S .

The converse, however, does not hold: We can have S | = c without having S /turnstileleft c . For example, let S consist of the single clause [¬ p ] and let c be [¬ q , q ] . Then, S clearly entails c even though it has no resolvents. In other words, as a form of reasoning, finding Resolution derivations is sound but not complete.

Despite this incompleteness, however, Resolution does have a property that allows it to be used without loss of generality to calculate entailments: Resolution is both sound and complete when c is the empty clause . In other words, there is a theorem that states that S /turnstileleft [] if and only if S | = [] . 4 This means that S is unsatisfiable if and only if S /turnstileleft [] . This provides us with a way of determining the satisfiability of any set of clauses, because all we need to do is search for a derivation of the empty clause. Because this works for any set S of clauses, we sometimes say that Resolution is refutation-complete .

## 4.1.2 An Entailment Procedure

Weare now ready to consider a symbol-level procedure for determining if KB | = α . The idea is to put both KB and ¬ α into CNF, as discussed before, and then to check if the resulting set S of clauses (for both) is unsatisfiable by searching for a derivation of the empty clause. As discussed, S is unsatisfiable if and only if KB ∪ {¬ α } is unsatisfiable, which holds if and only if KB | = α . This can be done using the nondeterministic procedure in Figure 4.1. What the procedure does is to repeatedly add resolvents to the input clauses S until either the empty clause is added (in which case there is a derivation of the empty clause) or no new clauses can be added (in which case there is no such derivation). Note that this is guaranteed to terminate: Each clause that gets added to the set is a resolvent of previous clauses, and so contains only literals mentioned in the original set S . There are only finitely many clauses with just these literals, and so eventually at step 2 we will not be able to find a pair of clauses that resolves to something new.

The procedure can be made deterministic quite simply: We need to settle on a strategy for choosing which pair of clauses to use when there

4 This theorem will carry over to quantified clauses later.

## of propositional clauses

input: a finite set S output: satisfiable or unsatisfiable

1. check if [] ∈ S ; if so, return unsatisfiable
2. otherwise, check if there are two clauses in S such that they resolve to produce another clause not already in S ; if not, return satisfiable
3. otherwise, add the new resolvent clause to S , and go back to step 1

## ■ FIGURE 4.1

A Resolution Procedure is more than one pair that would produce a new resolvent. One possibility is to use the first pair encountered; another is to use the pair that would produce the shortest resolvent. It might also be a good idea to keep track of which pairs have already been considered to avoid redundant checking. If we were interested in returning or printing out a derivation, we would of course also want to store with each resolvent pointers to its input clauses.

The procedure does not distinguish between clauses that come from the KB and those that come from the negation of α , which we will call the query . Observe that if we have a number of queries we want to ask for the same KB, we need only convert the KB to CNF once and then add clauses for the negation of each query. Moreover, if we want to add a new fact α to the KB, we can do so by adding the clauses for α to those already calculated for KB. Thus, to use this type of entailment procedure, it makes good sense to keep KB in CNF, adding and removing clauses as necessary.

Let us now consider some simple examples of this procedure in action. We start with the following KB:

Toddler

Toddler ⊃ Child

Child ∧ Male ⊃ Boy

Infant ⊃ Child

Child ∧ Female ⊃ Girl

Female

We can read these sentences as if they were talking about a particular person: The person is a toddler; if the person is a toddler then the person is a child; if the person is a child and male, then the person is a boy; if the person is an infant, then the person is a child; if the person

is a child and female, then the person is a girl; the person is female. In Figure 4.2, we graphically display a Resolution derivation showing that the person is a girl by showing that KB | = Girl . Observe that in this diagram we use a dashed line to separate the clauses that come directly from the KB or the negation of the query from those that result from applying Resolution. There are six clauses from the KB, one from the negation of the query (i.e., ¬ Girl ) and four new ones generated by Resolution. Each resolvent in the diagram has two solid lines pointing up to its input clauses. The resulting graph will never have cycles, because input clauses must always appear earlier in the derivation. Note that there are two clauses in the KB that are not used in the derivation and could be left out of the diagram.

A second example uses the following KB:

```
Sun ⊃ Mail (Rain ∨ Sleet) ⊃ Mail Rain ∨ Sun
```

These formulas can be understood as talking about the weather and the mail service on a particular day. In Figure 4.3, we have a Resolution derivation showing that KB | = Mail . Note that the formula (( Rain ∨ Sleet ) ⊃ Mail ) results in two clauses on conversion to CNF. If we wanted to show that KB /negationslash| = Rain for the same KB, we could do so by displaying a similar graph that contains the clause [¬ Rain ] and every possible resolvent, but does not contain the empty clause.

## 4.2 HANDLING VARIABLES AND QUANTIFIERS

Having seen how to do Resolution for the propositional case, we now consider reasoning with variables, terms, and quantifiers. Again, we will want to convert formulas into an equivalent clausal form. For simplicity, we begin by assuming that no existential quantifiers remain once negations have been moved inward. 5

1. eliminate ⊃ and ≡ , as before;
2. move ¬ inward so that it appears only in front of an atom, using the previous equivalences and the following two:

<!-- formula-not-decoded -->

5 We will see how to handle existentials in Section 4.2.3.

<!-- image -->

## ■ FIGURE 4.2

A First Example Resolution Derivation

<!-- image -->

A Second Example Resolution Derivation

3. standardize variables, that is, ensure that each quantifier is over a distinct variable by renaming them as necessary. This uses the following equivalences (provided that x does not occur free in α ):

<!-- formula-not-decoded -->

4. eliminate all remaining existentials (discussed later);
5. move universals outside the scope of ∧ and ∨ using the following equivalences (provided that x does not occur free in α ):

<!-- formula-not-decoded -->

6. distribute ∧ over ∨ , as before;
7. collect terms as before.

The result of this procedure is a quantified version of CNF, a universally quantified conjunction of disjunctions of literals that is once again logically equivalent to the original formula (ignoring existentials).

Again, it is convenient to use a clausal form of CNF. We simply drop the quantifiers (because they are all universal anyway), and we are left with a set of clauses, each of which is a set of literals, each of which is either an atom or its negation. An atom now is of the form P ( t 1, . . . , tn ), where the terms ti may contain variables, constants, and function symbols. 6 Clauses are understood exactly as they were before, except that variables appearing in them are interpreted universally. So, for example, the clausal formula

<!-- formula-not-decoded -->

stands for the CNF formula

<!-- formula-not-decoded -->

Before presenting the generalization of Resolution, it is useful to introduce special notation and terminology for substitutions. A substitution θ is a finite set of pairs { x 1/ t 1, . . . , xn / tn } where the xi are distinct variables and the ti are arbitrary terms. If θ is a substitution and ρ is a literal, then ρθ is the literal that results from simultaneously replacing each xi in ρ by ti . For example, if θ = { x / a , y / g ( x , b , z ) } , and ρ = P ( x , z , f ( x , y )), then ρθ = P ( a , z , f ( a , g ( x , b , z ))). Similarly, if c is a clause, c θ is the clause that results from performing the substitution on each literal. We say that a term, literal, or clause is ground if it contains no variables. We say that a literal ρ is an instance of a literal ρ ′ if for some θ , ρ = ρ ′ θ .

6 For now, we ignore atoms involving equality.

## 4.2.1 First-Order Resolution

Wenowconsider the Resolution rule as applied to clauses with variables. Themainideaisthat since clauses with variables are implicitly universally quantified, we want to allow Resolution inferences that can be made from any of their instances.

For example, suppose we have clauses

<!-- formula-not-decoded -->

Then, implicitly at least, we also have clauses

<!-- formula-not-decoded -->

which resolve to [¬ Q ( b ), ¬ R ( b , f ( a )) ] . We will define the rule of Resolution so that this clause is a resolvent of the two original ones.

The general rule of (binary) Resolution is as follows:

Suppose we are given a clause of the form c 1 ∪ { ρ 1 } containing some literal ρ 1, and a clause of the form c 2 ∪{ ρ 2 } containing the complement of a literal ρ 2. Suppose we rename the variables in the two clauses so that each clause has distinct variables, and there is a substitution θ such that ρ 1 θ = ρ 2 θ . Then, we can infer the clause ( c 1 ∪ c 2) θ consisting of those literals in the first clause other than ρ 1 and those in the second other than ρ 2, after applying θ .

We say in this case that θ unifies ρ 1 and ρ 2, and that θ is a unifier of the two literals.

With this new general rule of Resolution, the definition of a derivation stays the same, and ignoring equality, it is the case that S /turnstileleft [] if and only if S | = [] as before. 7

Wewill use the same conventions as before to show Resolution derivations in diagrams, except that we will often show the unifying substitution as a label near one of the solid lines. 8

Consider the following KB as an example:

∀ x . GradStudent ( x ) ⊃ Student ( x )

∀ x . Student ( x ) ⊃ HardWorker ( x )

GradStudent(sue)

7 For certain pathological cases, we actually require a slightly more general version of Resolution to get completeness. See Exercise 4.

8 Because it is sometimes not obvious which literals in the input clauses are being resolved, for clarity we use the solid lines to point to them in the input clauses.

An Example Resolution Derivation with Variables

<!-- image -->

In Figure 4.4, we show that KB | = HardWorker(sue) . Note that the conversion of this KB to CNF did not require either existentials or equality.

A slightly more complex derivation is presented in Figure 4.5. This is a Resolution derivation corresponding to the three-block problem first presented in Figure 2.1 of Chapter 2: If there are three stacked blocks where the top one is green and the bottom one is not green, is there a green block directly on top of a nongreen block? The KB here is

<!-- formula-not-decoded -->

where the three blocks are a , b , and c . Note that this KB is already in CNF. The query is

<!-- formula-not-decoded -->

whose negation contains no existentials or equalities.

Using a Resolution derivation it is possible to get answers to queries that we might think of as requiring computation. To do arithmetic, for example, we can use the constant zero to stand for 0, and succ to stand for the successor function. Every natural number can then be written as a ground term using these two symbols. For instance, the term

## ■ FIGURE 4.5

<!-- image -->

The Three-Block Problem stands for 5. We can use the predicate Plus ( x , y , z ) to stand for the relation x + y = z , and start with a KB that formalizes the properties of addition as follows:

<!-- formula-not-decoded -->

All the expected relations among triples of numbers are entailed by this KB. For example, in Figure 4.6, we show that 2 + 3 = 5 follows from this KB. 9 A derivation for an entailed existential formula like

<!-- formula-not-decoded -->

is similar, as shown in Figure 4.7. Here, we need to be careful to rename variables (using v and w ) to ensure that the variables in the input clauses are distinct. Observe that by examining the bindings for the variables we can locate the value of u : It is bound to succ ( v ), where v is bound to succ ( w ), and w to 3. In other words, the answer for the addition is correctly determined to be 5. As we will see in Chapter 5, this form of computation, including locating the answers in a derivation of an existential, is what underlies the PROLOG programming language.

9 For readability, instead of using terms like succ(succ(zero)) , we write the decimal equivalent, 2.

## ■ FIGURE 4.6

Arithmetic in FOL

<!-- image -->

## ■ FIGURE 4.7

An Existential Arithmetic Query

## 4.2.2 Answer Extraction

While it is often possible to get answers to questions by looking at the bindings of variables in a derivation of an existential, in full FOL the

<!-- image -->

situation is more complicated. Specifically, it can happen that a KB entails some ∃ x . P ( x ) without entailing P ( t ) for any specific t . For example, in the three-block problem in Figure 4.5, the KB entails that some block must be green and on top of a nongreen block, but not which.

One general method that has been proposed for dealing with answers to queries even in cases like these is the answer-extraction process . Here is the idea: We replace a query such as ∃ x . P ( x ) (where x is the variable we are interested in) by ∃ x . P ( x ) ∧ ¬ A ( x ) where A is a new predicate symbol occurring nowhere else, called the answer predicate . Since A appears nowhere else, it will normally not be possible to derive the empty clause from the modified query. Instead, we terminate the derivation as soon as we produce a clause containing only the answer predicate.

Toseethisinaction, we begin with an example having a definite answer. Suppose the KB is

Student(john)

Student(jane)

Happy(john)

and we wish to show that some student is happy. The query then is

∃ x . Student ( x ) ∧ Happy ( x ).

In Figure 4.8, we show a derivation augmented with an answer predicate to derive who that happy student is. The final clause can be interpreted as saying, 'An answer is John.' A normal derivation of the empty clause can be easily produced from this one by eliminating all occurrences of the answer predicate.

Observe that in this example we say that an answer is produced by the process. There can be many such answers, but each derivation only deals

<!-- image -->

Answer Predicate with a Definite Answer

with one. For example, if the KB had been

Student(john)

Student(jane)

Happy(john)

Happy(jane)

then in one derivation we might extract the answer jane , and in another, john .

Where the answer-extraction process especially pays off is in cases involving indefinite answers. Suppose, for example, our KB had been

Student(john)

Student(jane)

Happy(john) ∨ Happy(jane)

We can still see that there is a student who is happy, although we cannot say who. If we use the same query and answer extraction process, we get the derivation in Figure 4.9. In this case, the final clause can be interpreted as saying, 'An answer is either Jane or John,' which is as specific as the KB allows.

Finally, it is worth noting that the answer-extraction process can result in clauses containing variables. For example, if our KB is

∀ w . Student( f ( a , w ) )

∀ x ∀ z . Happy( f ( x , g ( z )) )

<!-- image -->

## ■ FIGURE 4.9

we get a derivation whose final clause is [ A ( f ( a , g ( z ))) ] , which can be interpreted as saying, 'An answer is any instance of the term f ( a , g ( z )).'

## 4.2.3 Skolemization

So far, in converting formulas to CNF, we have ignored existentials. For example, we could not handle facts in a KB like ∃ x ∀ y ∃ z . P ( x , y , z ), since we had no way to put them into CNF.

To handle existentials and represent such facts, we use the following idea: Because some individuals are claimed to exist, we introduce names for them (called Skolem constants and Skolem functions , for the logician who first introduced them) and represent facts using those names. If we are careful not to use the names anywhere else, what will be entailed will be precisely what was entailed by the original existential. For the formula just mentioned, for example, an x is claimed to exist, so call it a ; moreover, for each y , a z is claimed to exist, call it f ( y ). So instead of reasoning with ∃ x ∀ y ∃ z . P ( x , y , z ), we use ∀ y . P ( a , y , f ( y )), where a and f are Skolem symbols appearing nowhere else. Informally, if we think of the conclusions we can draw from this formula, they will be the same as those we can draw from the original existential (as long as they do not mention a or f ).

In general, then, in our conversion to CNF we eliminate all existentials (at step 4) by what is called Skolemization : Replace each existential variable by a new function symbol with as many arguments as there are universal variables dominating the existential. In other words, if we start with

<!-- formula-not-decoded -->

where existentially quantified y appears in the scope of universally quantified x 1, x 2, x 3, and only these, we end up with

<!-- formula-not-decoded -->

where f appears nowhere else.

If α is our original formula and α ′ is the result of converting it to CNF including Skolemization, then it is no longer the case that | = ( α ≡ α ′ ) as it was before. For example, ∃ x . P ( x ) is not logically equivalent to P ( a ), its Skolemized version. What can be shown, however, is that α is satisfiable if and only if α ′ is satisfiable, and this is really all we need for Resolution. 10

10 We do need to be careful, however, with answer extraction, not to confuse real constants (which have meaning in the application domain) with Skolem constants, which are generated only to avoid existentials.

Note that Skolemization depends crucially on the universal variables that dominate the existential. A formula like ∃ x ∀ yR ( x , y ) entails ∀ y ∃ xR ( x , y ), but the converse does not hold. To show that the former holds using Resolution, we show that

<!-- formula-not-decoded -->

is unsatisfiable. After conversion to CNF, we get the clauses

<!-- formula-not-decoded -->

(where a and b are Skolem constants) that resolve to the empty clause in one step. If we were to try the same with the converse, we would need to show that

<!-- formula-not-decoded -->

was unsatisfiable. After conversion to CNF, we get

<!-- formula-not-decoded -->

where f and g are Skolem functions. In this case, there is no derivation of the empty clause (nor should there be) because the two literals R ( x , g ( x )) and R ( f ( y ), y ) cannot be unified. 11 For logical correctness it is important to get the dependence of variables right. In one case, we had R ( a , y ) where the value of the existential x did not depend on universal y (i.e., in ∃ x ∀ yR ( x , y )); in the other case, we had the much weaker R ( f ( y ), y ) where the value of the existential x could depend on the universal (i.e., in ∀ y ∃ xR ( x , y )).

## 4.2.4 Equality

Sofar, we have ignored formulas containing equality. If we were to simply treat equality as a normal predicate, we would miss many unsatisfiable sets of clauses, for example, { a = b , b = c , a /negationslash= c } . To handle these, it is necessary to augment the set of clauses to ensure that all of the special properties of equality are taken into account. What we require are the clausal versions of the axioms of equality:

```
reflexitivity: ∀ x . x = x ; symmetry: ∀ x ∀ y . x = y ⊃ y = x ; transitivity: ∀ x ∀ y ∀ z . x = y ∧ y = z ⊃ x = z ;
```

11 To see this, note that if x is replaced by t 1 and y by t 2 , then t 1 would have to be f ( t 2 ) and t 2 would have to be g ( t 1 ). So t 1 would have to be f ( g ( t 1 )), which is impossible.

<!-- image -->

Using the Axioms of Equality substitution for functions: for every function symbol f of arity n , an axiom

<!-- formula-not-decoded -->

substitution for predicates: for every predicate symbol P of arity n , an axiom

<!-- formula-not-decoded -->

It can be shown that with the addition of these axioms, equality can be treated as a binary predicate, and soundness and completeness of Resolution for the empty clause will be preserved.

A simple example of the use of the axioms of equality can be found in Figure 4.10. In this example, the KB is

∀ x . Married(father( x ),mother( x ))

father(john)=bill and the query to derive is

Married(bill,mother(john)) .

Note that the derivation uses two of the axioms: reflexitivity and substitution for predicates.

Although the axioms of equality are sufficient for Resolution, they do result in a very large number of resolvents, and their use can easily come to dominate Resolution derivations. A more efficient treatment of equality is discussed in Section 4.3.7.

## 4.3 DEALING WITH COMPUTATIONAL INTRACTABILITY

The success we have had using Resolution derivations should not mislead us into thinking that Resolution provides a general effective solution to the reasoning problem.

## 4.3.1 The First-Order Case

Consider, for example, the KB consisting of a single formula (again in the domain of arithmetic):

∀ x ∀ y . LessThan(succ ( x ), y ) ⊃ LessThan( x , y ).

Suppose our query is LessThan(zero,zero) . Obviously, this should fail because the KB does not entail the query (nor its negation). The problem is that if we pose it to Resolution, we get derivations like the one shown in Figure 4.11. Although we never generate the empty clause, we might generate an infinite sequence looking for it. Among other things,

<!-- image -->

. . .

■ FIGURE 4.11

this suggests that we cannot simply use a depth-first procedure to search for the empty clause, because we run the risk of getting stuck on such an infinite branch.

We might ask if there is any way to detect when we are on such a branch, so that we can give it up and look elsewhere. The answer unfortunately is no. The FOL language is very powerful and can be used as a full programming language. Just as there is no way to detect when a program is looping, there is no way to detect if a branch will continue indefinitely.

This is quite problematic from a knowledge representation point of view, because it means that there can be no procedure that, given a set of clauses, returns satisfiable when the clauses are satisfiable and unsatisfiable otherwise. 12 However, we do know that Resolution is refutationcomplete: If the set of clauses is unsatisfiable, some branch will contain the empty clause (even if some branches may be infinite). So a breadthfirst search is guaranteed to report unsatisfiable when the clauses are unsatisfiable. When the clauses are satisfiable, the search may or may not terminate.

## 4.3.2 The Herbrand Theorem

We saw in Section 4.1 that in the propositional case we can run Resolution to completion, so we never have the nontermination problem. An interesting fact about Resolution in FOL is that it sometimes reduces to this propositional case. Given a set S of clauses, the Herbrand universe of S (named after the logician who first introduced it) is the set of all ground terms formed using just the constants and function symbols in S . 13 For example, if S mentions just constants a and b and unary function symbol f , then the Herbrand universe is the set

<!-- formula-not-decoded -->

The Herbrand base of S is the set of all ground clauses c θ where c ∈ S and θ assigns the variables in c to terms in the Herbrand universe.

Herbrand's Theorem states that a set of clauses is satisfiable if and only if its Herbrand base is. 14 The reason this is significant is that the Herbrand base is a set of clauses without variables, so it is essentially propositional. To reason with the Herbrand base it is not necessary to use unifiers and so on, and we have a sound and complete reasoning procedure that is guaranteed to terminate.

The catch in this approach (and there must be a catch, because no procedure can decide the satisfiability of arbitrary sets of clauses) is that

12 We will see in Chapter 5 that this is also true for the much simpler case of Horn clauses.

13 In case S mentions no constant or function symbols, we use a single constant, say a .

14 This applies to Horn clauses also, as discussed in Chapter 5.

the Herbrand base will typically be an infinite set of propositional clauses. It will, however, be finite when the Herbrand universe is finite (no function symbols and only finitely many constants appear in S ). Moreover, sometimes we can keep the universe finite by considering the 'type' of the arguments and values of functions, and include a term like f ( t ) only if the type of t is appropriate for the function f . For example, if our function is birthday (taking a person as argument and producing a date), we may be able to avoid meaningless terms like birthday(birthday(john)) in the Herbrand universe.

## 4.3.3 The Propositional Case

If we can get a finite set of propositional clauses, we know that the Resolution procedure in Figure 4.1 will terminate. But this does not make it practical. The procedure may terminate, but how long will it take? We might think that this depends on how good our procedure is at finding derivations. However, in 1985, Armin Haken proved that there are unsatisfiable propositional clauses c 1, . . . , cn such that the shortest derivation of the empty clause has on the order of 2 n steps. This answers the question definitively: No matter how clever we are at finding derivations, and even if we avoid all needless searching, any Resolution procedure will still take exponential time on such clauses, because it takes that long to get to the end of the derivation.

We might then wonder if this is just a problem with Resolution: Might there not be a better way to determine whether a set of propositional clauses is satisfiable? As it turns out, this question is one of the deepest ones in all of computer science and still has no definite answer. In 1972, Stephen Cook proved that the satisfiability problem was NP-complete: Roughly, any search problem where we are searching for an item satisfying a certain property, and where we can test in polynomial time whether a candidate item satisfies the property, can be recast as a propositional satisfiability problem. The importance of this result is that many problems of practical interest (in areas such as scheduling, routing, and packing) can be formulated as search problems of this form. 15 Thus a polynomial time algorithm for satisfiability (which Haken proved Resolution is not) would imply a polynomial time algorithm for all of these tasks. Because so many people have been unable to find good algorithms for any of them, it is strongly believed that propositional

15 An example is the so-called Traveling Salesman Problem: Given a graph with nodes standing for cities and edges with numbers on them standing for direct routes between cities that many kilometers apart, determine if there is a way to visit all the cities in the graph in less than some given number k of kilometers.

satisfiability cannot be solved at all in polynomial time. Proofs, however, like Haken's for Resolution, have been very hard to obtain.

## 4.3.4 The Implications

So what are the implications of these negative results? At the very least, they tell us that Resolution is not a panacea. For knowledge representation purposes, we would like to be able to produce entailments of a KB for immediate action, but determining the satisfiability of clauses may simply be too difficult computationally for this purpose.

We may need to consider some other options. One is to give more control over the reasoning process to the user. This is a theme that will show up in the procedural representations in Chapters 5 and 6 and others. Another option is to consider the possibility of using representation languages that are less expressive than full FOL or even full propositional logic. This is a theme that will show up in Chapters 5 and 9, among others. Much of the research in knowledge representation and reasoning can be seen as attempts to deal with this issue, and we will return to it in detail in Chapter 16.

On the other hand, it is worth observing that in some applications of Resolution it is reasonable to wait for answers, even for a very long time. Using Resolution to do mathematical theorem-proving , for example, to determine whether or not Goldbach's Conjecture or its negation follows from the axioms of number theory, is quite different from using Resolution to determine whether or not an umbrella is needed when it looks like rain. In the former case, we might be willing to wait for months or even years for an answer. There is an area of AI called automated theorem-proving whose subject matter is precisely the development of procedures for such mathematical applications.

The best we can hope for in such applications of Resolution is not a guarantee of efficiency or even of termination, but a way to search for derivations that eliminates unnecessary steps as much as possible. In the rest of this section, we will consider strategies that can be used to improve the search in this sense.

## 4.3.5 SAT Solvers

In the propositional case, various procedures have been proposed for determining the satisfiability of a set of clauses more efficiently than the Resolution procedure of Figure 4.1. Examples are the DP, TAB, and LS procedures presented in Exercises 6, 7, and 8, respectively. Instead of searching for a derivation that would show a set of clauses to be unsatisfiable, these procedures search for an interpretation that would show the clauses to be satisfiable. For this reason, the procedures are

called SAT solvers , and are often applied to clauses that are known to be satisfiable, but where the satisfying interpretation is not known.

However, the distance between the two sorts of procedures is not that great. For one thing, the Resolution procedure of Figure 4.1 can be adapted to finding a satisfying interpretation (see Exercise 9). Furthermore, as discussed in the exercises, the SAT solvers DP and TAB have the property that when they fail to find a satisfying interpretation, a Resolution derivation of the empty clause can be lifted directly from a trace of their execution. This implies that no matter how well DP or TAB work in practice, they must take exponential time on some inputs.

One interesting case is the procedure called GSAT in Exercise 10. This SAT solver is not known to be subject to any lower bounds related to the Haken result for Resolution. However, it does have drawbacks of its own: It is not even guaranteed to terminate with a correct answer in all cases.

## 4.3.6 Most General Unifiers

The most important way of avoiding needless search in a first-order derivation is to keep the search as general as possible. Consider, for example, two clauses c 1 and c 2, where c 1 contains the literal P ( g ( x ), f ( x ), z ) and c 2 contains ¬ P ( y , f ( w ), a ). These two literals are unified by the substitution

<!-- formula-not-decoded -->

and also by

<!-- formula-not-decoded -->

We may very well be able to derive the empty clause using θ 1, but if we cannot, we will need to consider other substitutions like θ 2 and so on.

The trouble is that both of these substitutions are overly specific. We can see that any unifier must give w the same value as x , and y the same as g ( x ), but we do not need to commit yet to a value for x . The substitution

<!-- formula-not-decoded -->

unifies the two literals without making an arbitrary choice that might preclude a path to the empty clause. It is a most general unifier (MGU).

More precisely, a most general unifier θ of literals ρ 1 and ρ 2 is a unifier that has the property that for any other unifier θ ′ , there is a further substitution θ ∗ such that θ ′ = θ · θ ∗ . 16 So starting with θ you can always

16 By θ · θ ∗ we mean the substitution such that for any literal ρ , ρ ( θ · θ ∗ ) = ( ρθ ) θ ∗ , that is, we apply θ to ρ and then apply θ ∗ to the result.

get to any other unifier by applying additional substitutions. For example, given θ 3, we can get to θ 1 by further applying x / b , and to θ 2 by applying x / f ( z ). Note that an MGU need not be unique, in that

<!-- formula-not-decoded -->

is also one for c 1 and c 2.

The key fact about MGUs is that (with certain restrictions that need not concern us here) we can limit the Resolution rule to MGUs without loss of completeness. This helps immensely in the search, because it dramatically reduces the number of resolvents that can be inferred from two input clauses. Moreover, an MGU of a pair of literals ρ 1 and ρ 2 can be calculated efficiently by the following procedure:

1. start with θ = {} ;
2. exit if ρ 1 θ = ρ 2 θ ;
3. otherwise get the disagreement set, DS , which is the pair of terms at the first place where the two literals disagree;

e.g., if ρ 1 θ = P ( a , f ( a , g ( z ), . . . )) and ρ 2 θ = P ( a , f ( a , u , . . . )), then DS = { u , g ( z ) } ;

4. find a variable v ∈ DS , and a term t ∈ DS not containing v ; if none, fail;
5. otherwise, set θ to θ ·{ v / t } , and go to step 2.

This procedure works very well in practice, although it can take exponential time on certain pathological cases. Moreover, an even better but more complex linear time algorithm exists.

Because MGUs greatly reduce the search and can be calculated efficiently, all Resolution-based systems implemented to date use them.

## 4.3.7 Other Refinements

A number of other refinements to Resolution have been proposed to help improve the search.

Clause Elimination The idea is to keep the number of clauses generated as small as possible, without giving up completeness, by using the fact that if there is a derivation to the empty clause at all, then there is one that does not use certain types of clause. Some examples are the following:

- ■ pure clauses: these are clauses that contain some literal ρ such that ρ does not appear anywhere;

- ■ tautologies: these are clauses that contain both ρ and ρ , and can be bypassed in any derivation;
- ■ subsumed clauses: these are clauses for which there already exists another clause with a subset of the literals (perhaps after a substitution).

Ordering Strategies The idea here is to prefer to perform Resolution steps in a fixed order, trying to maximize the chance of deriving the empty clause. The best strategy found to date (but not the only one) is unit preference , that is, to use unit clauses first. This is because using a unit clause together with a clause of length k always produces a clause of length k -1. By going for shorter and shorter clauses, the hope is to arrive at the empty clause more quickly.

Set of Support In a knowledge representation application, even if the KBandthe negation of a query are unsatisfiable, we still expect the KB by itself to be satisfiable. It therefore makes sense not to perform Resolution steps involving only clauses from the KB. The set of support strategy says that we are only allowed to perform Resolution if at least one of the input clauses has an ancestor in the negation of the query. Under the right conditions, this can be done without loss of completeness.

Special Treatment of Equality We examined earlier one way to handle equality using the axioms of equality explicitly. Because these can generate so many resolvents, a better way is to introduce a second rule of inference in addition to Resolution, called Paramodulation:

Suppose we are given a clause c 1 ∪{ t = s } where t and s are terms, and a clause c 2 ∪ { ρ [ t ′ ]} containing some term t ′ . Suppose we rename the variables in the two clauses so that each clause has distinct variables, and that there is a substitution θ such that t θ = t ′ θ . Then, we can infer the clause ( { c 1 ∪ c 2 ∪ ρ [ s ]} ) θ , which eliminates the equality atom, replaces t ′ by s , and then performs the θ substitution.

With this rule, it is no longer necessary to include the axioms of equality, and what would have required many steps of Resolution involving those axioms can be done in a single step. Using the earlier example, it is not hard to see that from

[ father ( john ) = bill ] and [ Married ( father ( x ), mother ( x )) ] , we can derive the clause [Married(bill,mother(john))] in a single Paramodulation step.

Sorted Logic The idea here is to associate sorts with all terms. For example, a variable x might be of sort Male , and the function mother might be of sort [ Person → Female ] . We might also want to keep a taxonomy of

sorts, for example, that Woman is a subsort of Person . With this information in place, we can refuse to unify P ( s ) with P ( t ) if the sorts of s and t are incompatible. The assumption here is that only meaningful (with respect to sorts) unifications can ever lead to the empty clause.

Connection Graph In the connection graph method, given a set of clauses, we precompute a graph with edges between any two unifiable literals of opposite polarity and labeled with the MGU of the two literals. In other words, we start by precomputing all possible unifications. The Resolution procedure, then, involves selecting a link, computing a resolvent clause, and inheriting links for the new clause from its input clauses after substitution. No unification is done at 'run time.' With this, Resolution can be seen as a kind of state-space search problem-find a sequence of links that ultimately produces the empty clause-and any technique for improving a state-space search (such as using a heuristic function) can be applied to Resolution.

Directional Connectives A clause like [¬ p , q ] , representing 'if p then q ,' can be used in a derivation in two ways: In the forward direction, if we derive a clause containing p , we then derive the clause with q ; in the backward direction, if we derive a clause containing ¬ q , we then derive the clause with ¬ p . The idea with directional connectives is to mark clauses to be used in one or the other direction only. For example, given a fact in a KB like

∀ x . Battleship ( x ) ⊃ Gray ( x )

we may wish to use this only in the forward direction, because it is probably a bad idea to work on deriving that something is gray by trying to derive that it is a battleship. Similarly, a fact like

∀ x . Person ( x ) ⊃ Has ( x , spleen )

might be used only in the backward direction, because it is probably a bad idea to derive having a spleen for every individual derived to be a person. This form of control over how facts are used is the basis for the procedural representation languages that will be discussed extensively in Chapter 6. From a logical point of view, however, great care is needed with directional connectives to ensure that completeness is not lost.

## 4.4 BIBLIOGRAPHIC NOTES

The Resolution principle was developed by Robinson [357]; Robinson also showed that Resolution is refutation-complete. An early, influential text on theorem proving was written by Chang and Lee [66]. Another

text in the area is by Fitting [132], who contrasts the use of conjunctive normal form in Resolution (as presented here) and disjunctive normal form in another theorem-proving method known as tableau . Resolution and tableau are currently the predominant techniques in implementing automated theorem provers.

Wos[431]providesaninteresting practical guide to the use of McCune's OTTER theorem prover as applied to the automated proof of theorems in algebra. Wos claims to have coined the term automated reasoning in 1980 [431, p. 2]. Leitsch [233] presents Resolution as a logical calculus. Wang [419] provides an early theorem prover based on another logical system known as Gentzen's 'sequent calculus' [154]. Wang's theorem prover was capable of mechanically proving a number of the results in Principia Mathematica [422].

The idea of using answer predicates for answer extraction is due to Green [167]. Skolemization is named after Thoralf Skolem [387, 388]. Haken's result, showing the existence of unsatisfiable sets of clauses where the shortest derivation of the empty clause takes exponentially many steps in the number of clauses, can be found in [176]. Cook's landmark complexity result appeared in [78]. Garey and Johnson [145] present a comprehensive survey of the field of computational complexity, including discussion of the Traveling Salesman Problem and other related problems.

The study of SAT solvers has stimulated interesting interactions among researchers in AI (e.g., [293]), computational complexity (e.g., [5]), and statistical physics (e.g., [289]). SAT can be seen as a special type of constraint satisfaction problem (CSP) (see the textbook by Dechter [99]), and some of the research in the area concerns both notions. References to some of the existing algorithms for SAT are found in the exercises at the end of this chapter.

The set-of-support refinement is discussed by Wos et al. [433]. The paramodulation technique was developed by Wos and Robinson [432]. The collection by Meinke and Tucker [287] discusses aspects of sorted logic. The connection graph method of precomputing unifications was introduced by Stickel [400]. Boyer and Moore [39] introduce a theorem prover based on mathematical induction. Knuth and Bendix [219] introduce a procedure for equational reasoning that is commonly used in term-rewriting systems.
