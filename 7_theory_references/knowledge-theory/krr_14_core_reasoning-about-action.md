# Knowiedge Representation and Reasoning

## ACTIONS

<!-- image -->

The language of FOL is sometimes criticized as being an overly 'static' representation formalism. Sentences of FOL are either true or false in an interpretation and stay that way. Unlike procedural representations or production systems, there is seemingly nothing in FOL corresponding to any sort of change .

In fact, there are two sorts of changes that we might want to consider. First, there is the idea of changing what is believed about the world. Although we will not dwell on it here, this is a very important aspect of real-world reasoning. Suppose α is a sentence saying that birds are the descendants of dinosaurs. At some point you might come to believe that α is true, perhaps by being told directly. If you had no beliefs about α before, this would be a straightforward process that involved adding α to your current KB. If you had previously thought that α was false, however, perhaps having concluded this from a number of other beliefs, dealing with the new information would be a much more complicated process. The study of which of your old beliefs to discard is an important area of research known as belief revision .

The second notion of change to consider is when the beliefs themselves are about a changing world. Instead of merely believing that John is a student, for example, you might believe that John was not a student initially, but that he became a student by enrolling at a university, and that he later graduated, and thus ceased to be a student. In this case, whereas the world you are imagining is certainly changing, the beliefs you have about John's history as a whole need not change at all. 1

1 Of course, we might also have changing beliefs about a changing world, but we will not pursue this here.

In this chapter, we will study how beliefs about a changing world of this sort can in fact be represented in a dialect of FOL called the situation calculus . This is not the only way to represent a changing world, but it is a simple and powerful way to do so. It also naturally lends itself to various sorts of reasoning, including planning, discussed separately in the next chapter.

## 14.1 THE SITUATION CALCULUS

One way of thinking about change is to imagine being in a certain static situation and having an action move you from that situation to a new situation. For example, you may be in the situation of standing emptyhanded next to a cup of coffee, and the action of picking it up moves you into the next situation, of holding it in your hand. The situation calculus is a dialect of FOL in which such situations and actions are explicitly taken to be objects in the domain. In particular, there are two distinguished sorts of first-order terms:

- ■ actions , such as jump (the act of jumping), kick ( x ) (kicking object x ), and put ( r , x , y ) (robot r putting object x on top of object y ). The constant and function symbols for actions are completely application dependent.
- ■ situations , which denote possible world histories. A distinguished constant S 0 and function symbol do are used. S 0 denotes the initial situation, before any action has been performed; do ( a , s ) denotes the new situation that results from performing action a in situation s .

For example, the situation term do ( pickup ( b 2), do ( pickup ( b 1), S 0)) denotes the situation that results from first picking up object b 1 in S 0 and then picking up object b 2. Note that this situation is not the same as do ( pickup ( b 1), do ( pickup ( b 2), S 0)), because they are different histories, even though for practical purposes there may be no reason to distinguish them.

## 14.1.1 Fluents

Predicates and functions whose values may vary from situation to situation are called fluents , and are used to describe what holds in a situation. By convention, the last argument of a fluent is a situation. For example, the fluent Holding ( r , x , s ) might stand for the relation of robot r holding object x in situation s . Thus, we can have formulas like

which says that robot r is not holding x in some situation s , but is holding x in the situation that results from picking it up in that situation. Note that in the situation calculus there is no distinguished 'current' situation. A single formula like this can talk about many different situations, past, present, or future.

Finally, a distinguished predicate Poss ( a , s ) is used to state that action a can be performed in situation s . For example,

<!-- formula-not-decoded -->

says that the robot r is able to pick up object x in the initial situation.

This completes the specification of the dialect of FOL that we will use to reason about actions.

## 14.1.2 Precondition and Effect Axioms

To reason about a changing world, it is necessary to have beliefs not only about what is true initially but also about how the world changes as the result of actions.

Actions typically have preconditions , that is, conditions that need to be true for the action to occur. For example, in a robotics setting, we might have the following:

- ■ a robot can pick up an object if and only if it is not holding anything, the object is not too heavy, and the robot is next to the object: 2

<!-- formula-not-decoded -->

- ■ it is possible for a robot to repair an object if and only if the object is broken and there is glue available:

<!-- formula-not-decoded -->

Actions typically also have effects , that is, fluents that are changed as a result of performing the action. For example,

- ■ dropping a fragile object causes it to break:

Fragile ( x ) ⊃ Broken ( x , do ( drop ( r , x ), s ));

- ■ repairing an object causes it to be unbroken:

¬ Broken ( x , do ( repair ( r , x ), s )).

2 In this chapter, free variables should be assumed to be universally quantified in the widest scope.

Formulasliketheseareoftencalled precondition axioms and effect axioms , respectively. 3 Effect axioms are called positive if they describe when a fluent becomes true, and negative otherwise.

## 14.1.3 Frame Axioms

To fully capture the dynamics of a situation, we need to go beyond the preconditions and effects of actions. With what we have discussed so far, if a fluent is not mentioned in an effect axiom for an action a , we would not know anything at all about it in the situation do ( a , s ). To really know how the world can change, it is also necessary to know what fluents are unaffected by performing an action. For example,

- ■ dropping an object does not change its color:

Color ( x , c , s ) ⊃ Color ( x , c , do ( drop ( r , x ), s ));

- ■ dropping an object y does not break an object x when x is not the same as y or x is not fragile:

<!-- formula-not-decoded -->

Formulas like these are often called frame axioms , because they limit or frame the effects of actions. Observe that we would not normally expect them to be entailed by the precondition or effect axioms for the actions involved.

Frame axioms do present a serious problem, however, sometimes called the frame problem . Simply put, it will be necessary to know and reason effectively with an extremely large number of frame axioms. Indeed, for any given fluent we would expect that only a very small number of actions affect the value of that fluent; the rest leave it invariant. For instance, an object's color is unaffected by picking things up, opening a door, using the phone, making linguini, walking the dog, electing a new prime minister of Canada, and so on. All of these will require frame axioms. It seems very counterintuitive that we should need to even think about these ≈ 2 × A × F facts (where A is the number of actions and F the number of fluents) about what does not change when we perform an action.

What counts as a solution to this problem? Suppose the person responsible for building a KB has written down all the relevant effect axioms.

3 These are called axioms for historical reasons: A KB can be thought of as the axioms of a logical theory (like number theory or set theory), with the entailed beliefs considered as theorems.

That is, for each fluent F ( /vector x , s ) and action a that can cause the fluent to change, we have an effect axiom of the form

<!-- formula-not-decoded -->

where φ ( /vector x , s ) is some condition on situation s . What we would like is a systematic procedure for generating all the frame axioms from these effect axioms. Moreover, if possible, we also want a parsimonious representation for them, because in their simplest form there are too many.

Why do we want such a solution? There are at least three reasons:

- ■ Frame axioms are necessary beliefs about a dynamic world that are not entailed by other beliefs we may have.
- ■ Frame axioms are a convenience for the KB builder. Generating the frame axioms automatically gives us modularity, because only the effect axioms need to be given by hand. This ensures there is no inadvertent omission or error.
- ■ Such a solution is useful for theorizing about actions. We can see what assumptions need to be made to draw conclusions about what does not change.

We will examine a simple solution to the frame problem in Section 14.2.

## 14.1.4 Using the Situation Calculus

Given a KB containing facts expressed in the situation calculus, there are various sorts of reasoning tasks we can consider. We will see in the next chapter that we can do planning. In Section 14.3, we will see that we can figure out how to execute a high-level action specification. Here we consider two basic reasoning tasks: projection and legality testing.

The projection task is the following: Given a sequence of actions and some initial situation, determine what would be true if those actions were performed starting in that initial situation. This can be formalized as follows:

Suppose that φ ( s ) is a formula with a single free variable s of the situation sort, and that /vector a is a sequence of actions 〈 a 1, . . . , an 〉 . To find out if φ ( s ) would be true after performing /vector a starting in the initial situation S 0, we determine whether or not KB | = φ ( do ( /vector a , S 0)), where do ( /vector a , S 0) is an abbreviation for do ( an , do ( an -1, . . . , do ( a 2, do ( a 1, S 0)) . . . )), and for S 0 itself when n = 0.

For example, using the effect and frame axioms presented in Sections 14.1.2 and 14.1.3, it follows that the fluent ¬ Broken ( b 2, s ) would hold after

## the sequence of actions

〈 pickup ( b 1), pickup ( b 2), drop ( b 2), repair ( b 2), drop ( b 1) 〉 .

## In other words, the fluent holds in the situation

s = do ( drop ( b 1), do ( repair ( b 2), do ( drop ( b 2), do ( pickup ( b 2), do ( pickup ( b 1), S 0))))).

It is a separate matter to determine whether or not the given sequence of actions could in fact be performed starting in the initial situation. This is called the legality testing task . For example, a robot might not be able to pick up more than one object at a time. We call a situation term legal if it is either the initial situation or the result of performing an action whose preconditions are satisfied starting in a legal situation. For example, although the term

<!-- formula-not-decoded -->

is well formed, it is not a legal situation, because the precondition for picking up b 2 (e.g., not holding anything) will not be satisfied in a situation where b 1 has already been picked up. So the legality task is determining whether a sequence of actions leads to a legal situation. This can be formalized as follows:

Suppose that /vector a is a sequence of actions 〈 a 1, . . . , an 〉 . To find out if /vector a can be legally performed starting in the initial situation S 0, we determine whether or not KB | = Poss ( ai , do ( 〈 a 1, . . . , ai -1 〉 , S 0)) for every i such that 1 ≤ i ≤ n .

Before concluding this section on the situation calculus, it is perhaps worth noting some of the representational limitations of this language:

- ■ single agent : there are no unknown or unobserved exogenous actions performed by other agents, and no unnamed events;
- ■ no time : we have not talked about how long an action takes, or when it occurs;
- ■ no concurrency : if a situation is the result of performing two actions, one of them is performed first and the other afterward;
- ■ discrete actions : there are no continuous actions like pushing an object from one point to another or filling a bathtub with water;
- ■ only hypotheticals : we cannot say that an action has occurred in reality, or will occur;

- ■ only primitive actions : there are no actions that are constructed from other actions as parts, such as iterations or conditionals.

Manyof these limitations can be dealt with by refinements and extensions to the dialect of the situation calculus considered here. We will deal with the last of these in Section 14.3. First we turn to a solution to the frame problem.

## 14.2 A SIMPLE SOLUTION TO THE FRAME PROBLEM

The solution to the frame problem we will consider depends on first putting all effect axioms into a normal form. Suppose, for example, that there are two positive effect axioms for the fluent Broken :

<!-- formula-not-decoded -->

NextTo ( b , x , s ) Broken ( x , do ( explode ( b ), s

<!-- formula-not-decoded -->

In other words, an object is broken if it is fragile and it was dropped, or something next to it exploded. Using a universally quantified action variable a , these can be rewritten as a single formula:

<!-- formula-not-decoded -->

Similarly, a negative effect axiom like

¬ Broken ( x , do ( repair ( r , x ), s )), saying that an object is not broken after it is repaired, can be rewritten as

<!-- formula-not-decoded -->

In general, for any fluent F ( /vector x , s ), we can rewrite all of the positive effect axioms as a single formula of the form

<!-- formula-not-decoded -->

and all the negative effect axioms as a single formula of the form

<!-- formula-not-decoded -->

where /Pi1 F ( /vector x , a , s ) and N F ( /vector x , a , s ) are formulas whose free variables are among the xi , a , and s .

## 14.2.1 Explanation Closure

Now imagine that we make a completeness assumption about the effect axioms we have for a fluent: Assume that formulas (1) and (2) characterize all the conditions under which an action a changes the value of fluent F . We can in fact formalize this assumption using what are called explanation closure axioms as follows:

<!-- formula-not-decoded -->

in other words, if F were false, and made true by doing action a , then condition /Pi1 F must have been true;

<!-- formula-not-decoded -->

in other words, if F were true, and made false by doing action a , then condition N F must have been true.

Informally, these axioms add an 'only if' component to the normal form effect axioms: (1) says that F is made true if /Pi1 F holds, whereas (3) says that F is made true only if /Pi1 F holds. 4 In fact, by rewriting them slightly, these explanation closure axioms can be seen to be disguised versions of frame axioms:

<!-- formula-not-decoded -->

In other words, F remains false after doing a when /Pi1 F is false, and F remains true after doing a when N F is false.

## 14.2.2 Successor State Axioms

If we are willing to make two assumptions about our KB, the formulas (1), (2), (3), and (4) can be combined in a particularly simple and elegant way. Specifically, we assume that our KB entails the following:

- ■ integrity of the effect axioms for every fluent F :

<!-- formula-not-decoded -->

4 Note that in (3) we need to ensure that F was originally false and was made true to be able to conclude that /Pi1 F held, and similarly for (4).

- ■ unique names for actions:

<!-- formula-not-decoded -->

The first assumption is merely that no action a satisfies the condition of making the fluent F both true and false. The second assumption is that the only action terms that can be equal are two identical actions with identical arguments.

With these two assumptions, it can be shown that for any fluent F , KB entails that (1), (2), (3), and (4) together are logically equivalent to the following formula:

<!-- formula-not-decoded -->

A formula of this form is called a successor state axiom for the fluent F because it completely characterizes the value of fluent F in the successor state resulting from performing action a in situation s . Specifically, F is true after doing a if and only if before doing a , /Pi1 F (the positive effect condition for F ) was true, or both F and ¬ N F (the negative effect condition for F ) were true. For example, for the fluent Broken , we have the following successor state axiom:

```
Broken ( x , do ( a , s )) ≡ ∃ r { a = drop ( r , x ) ∧ Fragile ( x ) } ∨ ∃ b { a = explode ( b ) ∧ NextTo ( b , x , s ) } ∨ Broken ( x , s ) ∧ ∀ r { a /negationslash= repair ( r , x ) }
```

This says that an object x is broken after doing action a if and only if a is a dropping action and x is fragile, or a is a bomb-exploding action when x is near to the bomb, or x was already broken and a is not the action of repairing it.

Note that it follows from this axiom that dropping a fragile object will break it. Moreover, it also follows logically that talking on the phone does not affect whether or not an object is broken (assuming unique names, i.e., talking on the phone is distinct from any dropping, exploding, or repairing action). Thus, a KB containing this single axiom would entail all the necessary effect and frame axioms for the fluent in question.

## 14.2.3 Summary

We have, therefore, a simple solution to the frame problem in terms of the following axioms:

- ■ precondition axioms, one per action,
- ■ successor state axioms, one per fluent,
- ■ unique name axioms for actions.

Observe that we do not get a small number of axioms at the expense of prohibitively long ones. The length of a successor state axiom is roughly proportional to the number of actions that affect the value of the fluent, and, as noted earlier, we do not expect in general that very many of the actions would change the value of any given fluent.

The conciseness and perspicuity of this solution to the frame problem clearly depends on three factors:

1. the ability to quantify over actions, so that only actions changing the fluent need to be mentioned by name;
2. the assumption that relatively few actions affect each fluent, which keeps the successor state axioms short;
3. the completeness assumption for the effects of actions, which allows us to conclude that actions that are not mentioned explicitly in effect axioms leave the fluent invariant.

The solution also depends on being able to put effect axioms in the normal form used earlier. This would not be possible, for example, if we had actions whose effects were nondeterministic . For example, imagine an action flipcoin whose effect is to make either the fluent Heads or the fluent Tails true. An effect axiom like

<!-- formula-not-decoded -->

cannot be put into the required normal form. In general, we need to assume that every action a is deterministic in the sense that all the given effect axioms are of the form

<!-- formula-not-decoded -->

Howtodealin some way with nondeterministic choice and other complex actions is the topic of the next section.

## 14.3 COMPLEX ACTIONS

So far, in our treatment of the situation calculus we have assumed that there are only primitive actions, with effects and preconditions independent of each other. We have no way of handling complex actions , that is to say, actions that have other actions as components. Examples of these are actions like the following:

- ■ conditionals : if the car is in the driveway then drive and otherwise walk;
- ■ iterations : while there are blocks on the table, remove one;
- ■ nondeterministic choice : pick a red block off the table and put it on the floor;

and others, as described later. What we would like to do is to define such actions in terms of their primitive components in such a way that we can inherit their solution to the frame problem. To do this, we need a compositional treatment of the frame problem for complex actions. This is precisely what we will provide, and we will see that it results in a novel kind of programming language.

## 14.3.1 The Do Formula

To handle complex actions in general, it is sufficient to show that for each complex action A we care about, there is a formula of the situation calculus, which we call Do ( A , s , s ′ ), that says that action A when started in situation s can terminate legally in situation s ′ . Because complex actions can be nondeterministic, there may be more than one such s ′ . Consider, for example, the complex action

[ pickup ( b 1) ; if InRoom ( kitchen ) then putaway ( b 1) else goto ( kitchen ) ] .

For this action to start in situation s and terminate legally in s ′ , the following sentence must be true:

```
Poss ( pickup ( b 1), s ) ∧ [ ( InRoom ( kitchen , do ( pickup ( b 1), s )) ∧ Poss ( putaway ( b 1), do ( pickup ( b 1), s )) ∧ s ′ = do ( putaway ( b 1), do ( pickup ( b 1), s ))) ∨ ( ¬ InRoom ( kitchen , do ( pickup ( b 1), s )) ∧ Poss ( goto ( kitchen ), do ( pickup ( b 1), s )) ∧ s ′ = do ( goto ( kitchen ), do ( pickup ( b 1), s ))) ]
```

In general, we define the formula Do recursively on the structure of the complex action as follows:

1. For any primitive action A , we have

<!-- formula-not-decoded -->

2. For the sequential composition of complex actions A and B , [ A ; B ] , we have

<!-- formula-not-decoded -->

3. For a conditional involving a test φ of the form [ if φ then A else B ] , we have

<!-- formula-not-decoded -->

<!-- formula-not-decoded -->

4. For a test action, [ φ ? ] , determining if a condition φ currently holds, we have

<!-- formula-not-decoded -->

5. For a nondeterministic branch to action A or action B , [ A | B ] , we have

<!-- formula-not-decoded -->

6. For a nondeterministic choice of a value for variable x , [ π x . A ] , we have

<!-- formula-not-decoded -->

7. For an iteration of the form [ while φ do A ] , we have

<!-- formula-not-decoded -->

where the ellipsis is an abbreviation for the conjunction of

<!-- formula-not-decoded -->

∀ s 1, s 2, s 3. φ ( s 1) ∧ Do ( A , s 1, s 2) ∧ P ( s 2, s 3) ⊃ P ( s 1, s 3). 6

5 If φ ( s ) is a formula of the situation calculus with a free variable s , then φ is that formula with the situation argument suppressed. For example, in a complex action we would use the test Broken ( x ) instead of Broken ( x , s ).

6 The rule for iteration involves second-order quantification : The P in this formula is a quantified predicate variable. The definition says that an iteration takes you from s to s ′ if and only if the smallest relation P satisfying certain conditions does so. The details are not of concern here.

Similar rules can be given for recursive procedures, and even constructs involving concurrency and prioritized interrupts. The main point is that what it means to perform these complex actions can be fully specified in the language of the situation calculus. What we are giving, in effect, is a purely logical semantics for many of the constructs of traditional programming languages.

## 14.3.2 GOLOG

The formalism just presented gives us a programming language that we will call GOLOG, which generalizes conventional imperative programming languages. 7 It includes the usual imperative constructs (sequence, iteration, etc.), as well as nondeterminism and other features. The main difference, however, is that the primitive statements of GOLOG are not operations on internal states, like assignment statements or pointer updates, but rather primitive actions in the world, such as picking up a block. Moreover, what these primitive actions are supposed to do is not fixed in advance by the language designer, but is specified by the user separately by precondition and successor state axioms.

Given that the primitive actions are not fixed in advance or executed internally, it is not immediately obvious what it should mean to execute a GOLOG program A . There are two steps:

1. find a sequence of primitive actions /vector a such that Do ( A , S 0, do ( /vector a , S 0)) is entailed by the KB;
2. pass the sequence of actions /vector a to a robot or simulator for actual execution in the world.

In other words, to execute a program we must first find a sequence of actions that would take us to a legal terminating situation for the program starting in the initial situation S 0, and then run that sequence.

Note that to find such a sequence it will be necessary to reason using the given precondition and effect axioms, performing both projection and legality testing. For example, suppose we have the program

<!-- formula-not-decoded -->

To decide between B and C , we need to determine whether Holding ( x , s ) would be true in the situation that results from performing action A .

7 The name comes from Algol in logic , after one of the original and influential programming languages.

## 14.3.3 An Example

To see how this would work, consider a simple example in a robotics domain involving three primitive actions, pickup ( x ) (picking up a block), putonfloor ( x ) (putting a block on the floor), and putontable ( x ) (putting a block on the table), and three fluents, Holding ( x , s ) (the robot is holding a block), OnFloor ( x , s ) (a block is on the floor), and OnTable ( x , s ) (a block is on the table).

The precondition axioms are the following:

- ■ Poss ( pickup ( x ), s ) ≡ ∀ z . ¬ Holding ( z , s );
- ■ Poss ( putontable ( x ), s ) ≡ Holding ( x , s ).
- ■ Poss ( putonfloor ( x ), s ) ≡ Holding ( x , s );

The successor state axioms are the following:

- ■ Holding ( x , do ( a , s )) a pickup ( x )
- ■ OnFloor ( x , do ( a , s )) ≡ a = putonfloor ( x ) ∨
- ≡ = ∨ Holding ( x , s ) ∧ a /negationslash= putonfloor ( x ) ∧ a /negationslash= putontable ( x );

OnFloor ( x , s ) ∧ a /negationslash= pickup ( x );

- ■ OnTable ( x , do ( a , s )) a putontable ( x )
- ≡ = ∨ OnTable ( x , s ) ∧ a /negationslash= pickup ( x ).

We might also have the following facts about the initial situation:

- ■ ¬ Holding ( x , S 0);
- ■ OnTable ( x , S 0) ≡ ( x = b 1) ∨ ( x = b 2).

So initially, the robot is not holding anything, and b 1 and b 2 are the only blocks on the table. Finally, we can consider two complex actions-removing a block and clearing the table:

- ■ proc RemoveBlock ( x ) : [ pickup ( x ) ; putonfloor ( x ) ] ;
- ■ proc ClearTable : while ∃ x . OnTable ( x ) do π x [ OnTable ( x )? ; RemoveBlock ( x ) ] .

This completes the specification of the example.

To execute the GOLOG program ClearTable , it is necessary to first find an appropriate terminating situation, do ( /vector a , S 0), which determines the actions /vector a to perform. To find this situation, we can use Resolution theorem-proving with answer extraction for the query

We omit the details of this derivation, but the result will yield a value for s like

<!-- formula-not-decoded -->

from which the desired sequence starting from S 0 is

〈 pickup ( b 1), putonfloor ( b 1), pickup ( b 2), putonfloor ( b 2) 〉 .

In a more general setting, an answer predicate could be necessary. In fact, in some cases it may not be possible to obtain a definite sequence of actions. This happens, for example, if what is known about the initial situation is that either block b 1 or block b 2 is on the table, but not which.

Observe that if what is known about the initial situation and the actions can be expressed as Horn clauses, the evaluation of GOLOG programs can be done directly in PROLOG. Instead of expanding Do ( A , s , s ′ ) into a long formula of the situation calculus and then using Resolution, we write PROLOG clauses such as

```
do(A,S1,S2) :/* for primitive actions */ prim_action(A), poss(A,S1), S2=do(A,S1). do(seq(A,B),S1,S2) :-/* for sequences */ do(A,S1,S3), do(B,S3,S2). do(while(F,A),S1,S2) :-/* for while loops (test false) */ not holds(F,S1), S2=S1. do(while(F,A),S1,S2) :-/* for while loops (test true) */ holds(F,S1), do(seq(A,while(F,A)),S1,S2).
```

and so on. Then the PROLOG goal

```
?-do(clear_table,s0,S).
```

would return the binding for the final situation.

This idea of using Resolution with answer extraction to derive a sequence of actions to perform will be taken up again in the next chapter on planning. When the problem can be reduced to PROLOG, we get a convenient and efficient way of generating a sequence of actions. This has proven to be an effective method of providing high-level control for a robot.

## 14.4 BIBLIOGRAPHIC NOTES

The situation calculus was first introduced by McCarthy [276]. However, the variant of the situation calculus used in the text was developed by

Reiter (see [348] for a comprehensive treatment, and also Pirri and Reiter [328]). Under the McCarthy view, a situation is a complete state of the world at some point in time, while Reiter's view is that a situation is a history of actions (i.e., the sequence leading from the initial situation to the current situation). For a discussion of some of the shortcomings of the situation calculus, see Gelfond et al. [149].

The frame problem was first raised by McCarthy and Hayes [282]. Explanation closure axioms were suggested by Schubert [371] (see also [372]) following proposals by Haas [175] and Pednault [322]. The solution to the frame problem proposed by Reiter [347] extends these ideas with the introduction of successor state axioms.

For a discussion of circumscription and the situation calculus, see Baker [22, 23] (see also Kartha [210], and Kartha and Lifschitz [211]). Shanahan [379] gives a comprehensive treatment of the use of circumscription in the situation calculus and solutions to the frame problem. Frame fluents are discussed by Lifschitz [252]. Shoham [384] discusses the idea of chronological ignorance and minimization in reasoning about action.

In addition to the frame problem, related problems concerning reasoning about action have been investigated. The qualification problem was first discussed by McCarthy [277], and the ramification problem by Finger [131]. Recent work in this area has investigated the use of explicit notions of causality in dealing with these problems [256, 273, 274, 313, 364, 409].

The GOLOG language is introduced by Levesque et al. [246]. Reiter [348] gives an account of developments in reasoning about action leading to GOLOG and presents a number of GOLOG variants. Some important extensions of GOLOG include CONGOLOG (concurrency and interrupts) [92], INDIGOLOG (incremental deterministic) [93], STGOLOG (stochastic) [348, Chapter 12], DTGOLOG (decision theoretic) [38], and CCGOLOG (concurrent, continuous) [169]. Funge [137] introduces the Cognitive Modeling Language, which is influenced by GOLOG; he uses this language for animation and automated cinematography. GOLOG itself has been used to control mail delivery robots [237], a museum tour guide [62], and robot soccer robots [116]. LEGOLOG [245] is a system that uses GOLOG to control LEGO MINDSTORMS robots.

Alternative approaches to reasoning about action include the event calculus by Kowalski and Sergot [226], the A languages [24, 148], the features and fluents framework by Sandewall [363], and the Fluent Calculus [189] (see also Thielscher [410]).

The area of belief revision, mentioned briefly at the start of the chapter, has an extensive literature of its own. The main logic-based approach to belief revision is that developed by Alchourrón, Gärdenfors, and Makinson (commonly referred to as the AGM approach) [10, 141, 142, 144] (but see also [7, 8, 9]). A comprehensive text on this type of belief revision is Hansson [179]. The relationship between AGM belief revision

and nonmonotonic reasoning is discussed in Makinson and Gärdenfors [263] and Rott [358]. Katsuno and Mendelzon [213] suggest that AGM belief revision is suited to reasoning about a static world in which a reasoning entity changes its beliefs due to mistakes or incompleteness in its beliefs. They introduce the idea of belief update as a distinct form of change for dynamic worlds in which the process of change is brought about due to actions that alter the world. It can be argued that AGM revision is an analogue of Bayesian conditionalization, whereas update is an analogue of Lewis's imaging [248]. There are various implementations of AGM belief revision systems [104, 105, 164, 424, 425]. For discussion of belief change in the situation calculus, see Shapiro et al. [380], which combines revision and update. Boutilier [37] also combines revision and update in a generalized framework (see also Friedman and Halpern [136]).
