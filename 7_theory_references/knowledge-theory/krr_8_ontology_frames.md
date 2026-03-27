# Knowiedge Representation and Reasoning

## OBJECT-ORIENTED REPRESENTATION

One property shared by all of the representation methods we have considered so far is that they are flat : Each piece of representation is self-contained and can be understood independently of any other. Recall that when we discussed logical representations in Chapter 3, we observed that information about a given object we might care about could be scattered among any number of seemingly unrelated sentences. With production system rules and the procedures in procedural systems, we have the corresponding problem: Knowledge about a given object or type of object could be scattered around the knowledge base.

As the number of sentences or procedures in a KB grows, it becomes critical to organize them in some way. As we have seen, in a production system, rule sets can be organized by their context of application, but this is primarily a control structure convenience for grouping items by when they might execute. A more representationally motivated approach would be to group facts or rules in terms of the kinds of objects they pertain to. Indeed, it is very natural to think of knowledge itself not as a mere collection of sentences, but rather as structured and organized in terms of what the knowledge is about , the objects of knowledge. In this chapter, we will examine a procedural knowledge representation formalism that is object-oriented in this way.

## 8.1 OBJECTS AND FRAMES

The objects that we care about range far and wide, from physical objects like houses and people, to more conceptual objects like courses and

trips, and even to reified abstractions like events and relations. Each of these types of object has its own parts , some physical (roof, doors, rooms, fixtures, etc.; arms, torso, head, etc.), and some more abstract (course title, teacher, students, meeting time, etc.; destination, conveyance, departure date, etc.). The parts are constrained in various ways: The roof has to be connected to the walls in a certain way, the departure date and the first leg of a trip have to be related, and so on. The constraints between the parts might be expressed procedurally, such as by the registration procedure that connects a student to a course, or the procedure for reserving an airline seat that connects the second leg of a trip to the first. Also, some types of objects might have procedures of other sorts that are crucial to our understanding of them: procedures for recognizing bathrooms in houses, for reserving hotel rooms on trips, and so on. In general, in a procedural object-oriented representation system, we consider the kinds of reasoning operations that are relevant for the various types of objects in our application, and we design procedures to deal with them.

In one of the more seminal papers in the history of knowledge representation, Marvin Minsky in 1975 suggested the idea of using objectoriented groups of procedures to recognize and deal with new situations. Minsky used the term frame for the data structure used to represent these situations. Although the original intended application of frames as a knowledge representation was for recognition, the idea of grouping related procedures in this way for reasoning has much wider applicability. Among its more natural applications we might find the kind of relationship recognition common in story understanding, data monitoring in which we look for key situations to arise, and propagation and enforcement of constraints in planning tasks.

## 8.2 A BASIC FRAME FORMALISM

To examine the way frames can be used for reasoning, it will help us to have a formal representation language to express their structure. For the sake of discussion, we will keep the language simple, although extremely elaborate frame languages have been developed.

## 8.2.1 Generic and Individual Frames

For our purposes, there are two types of frames: individual frames , used to represent single objects, and generic frames , used to represent categories or classes of objects. An individual frame is a named list of 'buckets' into which values can be dropped. The buckets are called slots , and the items that go into them are called fillers . Individual

frames are similar to the working memory elements of production systems seen in Chapter 7. Schematically, an individual frame looks like this:

<!-- formula-not-decoded -->

The frame and slot names are atomic symbols; the fillers are either atomic values (like numbers or strings) or the names of other individual frames.

Notationally, the names of generic frames appear here capitalized, while individual frames will be in uncapitalized mixed case. Slot names will be capitalized and prefixed with a ':'. For example, we might have the following frames:

```
( tripLeg123 < :INSTANCE-OF TripLeg > < :Destination toronto > . . . ) ( toronto < :INSTANCE-OF CanadianCity > < :Province ontario > < :Population 4.5M > . . . )
```

Individual frames also have a special distinguished slot called :INSTANCE-OF , whose filler is the name of a generic frame indicating the category of the object being represented. We say that the individual frame is an instance of the generic one, so, in the example, toronto is an instance of CanadianCity .

Generic frames, in their simplest form, have a syntax that is similar to individual frames:

```
( CanadianCity < :IS-A City > < :Province CanadianProvince > < :Country canada > )
```

In this case, slot fillers are the names of either generic frames (like CanadianProvince ) or individual ones (like canada ). Instead of an :INSTANCE-OF slot, generic frames can have a distinguished slot called :IS-A , whose filler is the name of a more general generic frame. We say that the generic frame is a specialization of the more general one, for example, CanadianCity is a specialization of City .

Slots of generic frames can also have attached procedures . In the simple case we consider here, there are two types, IF-ADDED and IF-NEEDED , which are object-oriented versions of the if-added and if-needed procedures from Chapter 6. The syntax is illustrated in these examples:

```
( Table < :Clearance [ IF-NEEDED ComputeClearanceFromLegs ] > . . . ) ( Lecture < :DayOfWeek WeekDay > < :Date [ IF-ADDED ComputeDayOfWeek ] > . . . )
```

Note that a slot can have both a filler and an attached procedure in the same frame.

## 8.2.2 Inheritance

As we will see, much of the reasoning that is done with a frame system involves creating individual instances of generic frames, filling some of the slots with values, and inferring some other values. The :INSTANCE-OF and :IS-A slots have a special role to play in this process. In particular, the generic frames can be used to fill in values that are not mentioned explicitly in the creation of the instance, and they can also trigger additional actions when slot fillers are provided.

For example, if we ask for the :Country of the toronto frame, we can determine that it is canada by using the :INSTANCE-OF slot, which points to CanadianCity , where that value is given. The process of passing information from generic frames down through their specializations and eventually to their instances is called inheritance of properties (the 'child' frames inherit properties from their 'parents'), and we say that toronto inherits the :Country property from CanadianCity . If we had not provided a filler for the :Province of toronto , we would still know by inheritance that we were looking for an instance of CanadianProvince (which could be useful in a recognition task). Similarly, if we had not provided a filler for :Population , but we also had the following frame,

<!-- formula-not-decoded -->

then by using both the :INSTANCE-OF slot of toronto and the :IS-A slot of CanadianCity , we would know by inheritance that we were looking for an instance of NonNegativeNumber .

The inheritance of attached procedures works analogously. If we create an instance of Table , and we need to find the filler of the :Clearance

slot for that instance, we can use the attached IF-NEEDED procedure to compute the clearance of that table from the height of its legs. This procedure would also be used through inheritance if we created an instance of the frame MahoganyCoffeeTable , where we had the following:

```
( CoffeeTable < :IS-A Table > . . . ) ( MahoganyCoffeeTable < :IS-A CoffeeTable > . . . )
```

Similarly, if we create an instance of the Lecture frame with a lecture date specified explicitly, the attached IF-ADDED procedure would fire immediately to calculate the day of the week for the lecture, filling the slot :DayOfWeek . If we later changed the :Date slot, the :DayOfWeek slot would again be changed by the same procedure.

One of the distinguishing features of the inheritance of properties in frame systems is that it is defeasible . By this we mean that we use an inherited value only if we cannot find a filler otherwise. So a slot filler in a generic frame can be overridden explicitly in its instances and in its specializations. For example, if we have a generic frame like

<!-- formula-not-decoded -->

we are saying that instances of Elephant have a certain :EarSize and :Color property by default . We might have the following other frames:

```
( raja < :INSTANCE-OF Elephant > < :EarSize small > . . . ) ( RoyalElephant < :IS-A Elephant > < :Color white > . . . ) ( clyde < :INSTANCE-OF RoyalElephant > . . . )
```

In this case, raja inherits the gray color of elephants, but has small ears; clyde inherits the large ears from Elephant via RoyalElephant , but inherits the white color from RoyalElephant , overriding the default from Elephant .

Normally in frame systems, all values are understood as default values, and nothing is done automatically to check the validity of an explicitly provided filler. So, for example, nothing stops us from creating an individual frame like

```
( city135 < :INSTANCE-OF CanadianCity > < :Country holland > )
```

It is also worth mentioning that in many frame systems, individual frames are allowed to be instances of (and generic frames are allowed to be specializations of) more than one generic frame. For example, we might want to say that

```
( AfricanElephant < :IS-A Elephant > < :IS-A AfricanAnimal > . . . )
```

with properties inherited from both generic frames. This, of course, complicates inheritance considerably, because the values from Elephant may conflict with those from AfricanAnimal . We will further examine this more general form of inheritance in Chapter 10.

## 8.2.3 Reasoning with Frames

Theprocedures attached to frames give us a flexible, organized framework for computation. Reasoning within a frame system usually starts with the system's 'recognizing' an object as an instance of a generic frame, and then applying procedures triggered by that recognition. Such procedure invocations can then produce more data or changes in the knowledge base that can cascade to other procedure calls. When no more procedures are applicable, the system halts.

More specifically, the basic reasoning loop in a frame system has these three steps:

1. a user or external system using the frame system as its knowledge representation declares that an object or situation exists, thereby instantiating some generic frame;
2. any slot fillers that are not provided explicitly but can be inherited by the new frame instance are inherited;
3. for each slot with a filler, any IF-ADDED procedure that can be inherited is run, possibly causing new slots to be filled, or new frames to be instantiated, and the cycle repeats.

If the user, the external system, or an attached procedure requires the filler of a slot, then we get the following behavior:

1. if there is a filler stored in the slot, then that value is returned;
2. otherwise, any IF-NEEDED procedure that can be inherited is run, calculating the filler for the slot, but potentially also causing other slots to be filled, or new frames to be instantiated.

If neither of these produce a result, then the value of the slot is considered to be unknown. Note that in this account, the inheritance of property values is done at the time the individual frame is created, but IF-NEEDED procedures, which calculate property values, are only invoked as required. Other schemes are possible.

This comprises the local reasoning involving a single frame. When constructing a frame knowledge base, one would also think about the global structure of the KB and how computation should produce the desired overall reasoning. Typically, generic frames are created for any major object-type or situation-type required in the problem-solving. Any constraints between slots are expressed by the attached IF-ADDED and IF-NEEDED procedures. As in the procedural systems of Chapter 6, it is up to the designer to decide whether reasoning should be done in a data-directed or goal-directed fashion.

In this account, default values are filled in whenever they are available on slots. It is worth noting that in the original, psychological view that first gave rise to frames, defaults were considered to play a major role in scene, situation, and object recognition; it was felt that people were prone to generalize from situations they had seen before, and that they would assume that objects and situations were 'typical'-had key aspects taking on their normal default values-unless specific features in the individual case were noticed to be exceptional.

Overall, given the constraints between slots that are enforced by attached procedures, we can think of a frame knowledge base as a symbolic 'spreadsheet,' with constraints between the objects we care about being propagated by attached procedures. But the procedures in a frame KB can do a lot more, including invoking complex actions by the system.

## 8.3 AN EXAMPLE: USING FRAMES TO PLAN A TRIP

We now turn our attention to developing an example frame system to see how these representations work in practice. This is a form of knowledge engineering that is quite different from the logical approach considered in Chapter 3. The example will be part of a scheme for planning trips.

■

We will see how the 'symbolic spreadsheet' style of reasoning in frame systems is used. This might be particularly useful in supporting the documentation one often uses in a company for reporting expenses.

The basic structure of our representation involves two main types of frames: Trip and TravelStep . A Trip will have a sequence of TravelStep s, linked together by appropriate slots. A TravelStep will usually terminate in a LodgingStay , except when there are two travel legs in a single day, or when it is the last leg of a trip.

In order to make the correspondences work out correctly (and to be able to keep track of what is related to what), a LodgingStay will use slots to point to its arriving TravelStep and its departing TravelStep . Similarly, TravelStep s will indicate the LodgingStay s at their origin and destination. Graphically, for a trip with three legs (instances of TravelStep ), we might sketch the relationships as in Figure 8.1.

Using the obvious slot names, a Trip in general will look like this:

(

```
Trip < :FirstStep TravelStep > < :Traveler Person > < :BeginDate Date > < :EndDate Date > < :TotalCost Price > . . . )
```

FIGURE 8.1

<!-- image -->

A specific Trip , say trip17 , might look like this:

## ( trip17

```
< :INSTANCE-OF Trip > < :FirstStep travelStep17a > < :Traveler ronB > < :BeginDate 11/13/98 > < :EndDate 11/18/98 > < :TotalCost $1752.45 > . . . )
```

In general, instances of TravelStep and LodgingStay will share some properties (e.g., each has a beginning date, an end date, a cost, and a payment method), so for representational conciseness, we might posit a more general category, TripPart , of which the two other frames would be specializations:

```
( TripPart < :BeginDate Date > < :EndDate Date > < :Cost Price > < :PaymentMethod FormOfPayment
```

```
> . . . ) ( LodgingStay < :IS-A TripPart > < :Place City > < :LodgingPlace LodgingPlace > < :ArrivingTravelStep TravelStep > < :DepartingTravelStep TravelStep > . . . ) ( TravelStep < :IS-A TripPart > < :Origin City > < :Destination City > < :OriginLodgingStay LodgingStay > < :DestinationLodgingStay LodgingStay > < :Means FormOfTransportation > < :DepartureTime Time > < :ArrivalTime Time > < :NextStep TravelStep > < :PreviousStep TravelStep > . . . )
```

This gives us our basic overall structure for a trip. Next we embellish the frame structure with various defaults as well as procedures that will help us enforce constraints. For example, our trips might most often be made by air, in which case the default filler for the :Means slot of a TravelStep should be airplane :

```
( TravelStep < :Means airplane > . . . )
```

We might also make a habit of paying for parts of trips with a Visa card:

```
( TripPart < :PaymentMethod visaCard > . . . )
```

However, perhaps because it provides insurance, we may prefer American Express for travel steps, overriding this default:

```
( TravelStep < :PaymentMethod americanExpressCard > . . . )
```

As indicated earlier, not all inherited fillers of slots will necessarily be specified as fixed values; it may be more appropriate to compute them from the current circumstances. For example, it would be appropriate to automatically set up the origin of a travel step as our home airport, say Newark, as long as there was no previous travel step-in other words, Newark is the default airport for the beginning of a trip. To do this we introduce two pieces of notation:

- ■ if x refers to an individual frame and y to a slot, then xy refers to the filler of the slot for the frame; 1
- ■ SELF will be a way to refer to the frame currently being processed.

Our travel step description would then be augmented to look like this:

```
( TravelStep < :Origin [ IF-NEEDED { if no SELF :PreviousStep then newark else SELF :PreviousStep:Destination }] > . . . )
```

1 Note that we do not write x : y , because we are assuming that the slot y already begins with a ':'.

This attached procedure says that for any TravelStep , if we want its origin city, use the destination of the previous TravelStep , or newark if there is none.

Another useful thing to do with a travel planning symbolic spreadsheet would be to compute the total cost of a trip from the costs of each of its parts:

```
( Trip < :TotalCost [ IF-NEEDED { let result ← 0 ; let x ← SELF :FirstStep ; repeat { if exists x :NextStep then { result ← result + x :Cost if exists x :DestinationLodgingStay then result ← result + x :DestinationLodgingStay:Cost ; x ← x :NextStep } else return result + x :Cost }}] > . . . )
```

This IF-NEEDED procedure (written in a suggestive pseudocode) iterates through the travel steps, starting at the trip's :FirstStep . At each step, it adds the cost of the step itself ( x :Cost ) to the previous result, and if there is a subsequent step, the cost of the lodging stay between those two steps, if any ( x :DestinationLodgingStay:Cost ).

Another useful thing to expect an automatic travel documentation system to do would be to create a skeletal lodging stay instance each time a new travel leg was added. The following IF-ADDED procedure does a basic form of this:

```
( TravelStep < :NextStep [ IF-ADDED { if SELF :EndDate /negationslash= SELF :NextStep:BeginDate then SELF :DestinationLodgingStay ← SELF :NextStep:OriginLodgingStay ← create new LodgingStay with :BeginDate = SELF :EndDate and with :EndDate = SELF :NextStep:BeginDate and with :ArrivingTravelStep = SELF and with :DepartingTravelStep = SELF :NextStep . . . }] > . . . )
```

Note that the first thing done is to confirm that the next travel leg begins on a different day than the one we are starting with ends; presumably no lodging stay is needed if the two travel legs join on the same day.

Note also that the default :Place of a LodgingStay (and other fillers) could also be calculated as another piece of automatic processing:

( LodgingStay

&lt; :Place [ IF-NEEDED { SELF :ArrivingTravelStep:Destination }] &gt; . . . )

This might be a fairly weak default, however, and its utility would depend on the particular application. It is quite possible that a traveller's preferred default city for lodging is different than the destination city for the arriving leg of the trip (e.g., flights may arrive in San Francisco, but I may prefer as a default to stay in Palo Alto).

## 8.3.1 Using the Example Frames

Wenowconsider how the various frame fragments we have created might work together in specifying a trip. Imagine that we propose a trip to Toronto on December 21, 2006, returning home the following day. First, we create an individual frame for the overall trip (call it trip18 ), and one for the first leg of the trip:

## ( trip18 &lt; :INSTANCE-OF Trip &gt; &lt; :FirstStep travelStep18a &gt; ) ( travelStep18a &lt; :INSTANCE-OF TravelStep &gt; &lt; :Destination toronto &gt; &lt; :BeginDate 12/21/06 &gt; &lt; :EndDate 12/21/06 &gt; )

Because we know we are to return home the next day, we create the second leg of the trip:

## ( travelStep18b

- &lt; :INSTANCE-OF TravelStep &gt;
- &lt; :Destination newark &gt;
- &lt; :BeginDate 12/22/06 &gt;
- &lt; :EndDate 12/22/06 &gt;
- &lt; :PreviousStep travelStep18a &gt; )

The state of affairs after creating travelStep18b is pictured in Figure 8.2.

<!-- image -->

Travel Example with Two Legs

To complete the initial setup, travelStep18a will need its :NextStep slot filled with travelStep18b . (Note that this could be done automatically with an IF-ADDED procedure on travelStep:PreviousStep triggered from travelStep18b .) As a consequence of the assignment of travelStep18b as the :NextStep of travelStep18a , a default LodgingStay is automatically created to represent the overnight stay between those two legs of the trip (using the IF-ADDED procedure on the :NextStep slot):

## ( lodgingStay18a

- &lt; :INSTANCE-OF LodgingStay &gt;
- &lt; :BeginDate 12/21/06 &gt;
- &lt; :EndDate 12/22/06 &gt;
- &lt; :ArrivingTravelStep travelStep18a &gt;
- &lt; :DepartingTravelStep travelStep18b &gt; )

Note that the IF-NEEDED procedure for the :Place slot of LodgingStay would infer a default filler of toronto for lodgingStay18a , if required. Once we have established the initial structure, we can see how the :Means slot of either step would be filled by default, and a query about the :Origin slot of either step would produce an appropriate default value, as in Figure 8.3 (note that we have included in the figure the values derived by the IF-NEEDED procedures).

The Travel Example with Lodging Stay

<!-- image -->

For a final illustration, imagine that we have over the course of our trip filled in the :Cost slots for each of the instances of TripPart as follows: travelStep18a:Cost is $321.00; travelStep18b:Cost is $321.00; and lodgingStay18b:Cost is $124.75. If we ask for the :TotalCost of the entire trip, the IF-NEEDED procedure defined earlier will come into play (assuming the :TotalCost slot has not already been filled manually). Given the final state of the trip as completed by the cost assertions, the calculation proceeds as follows:

- ■ result is initialized to 0 , and x is initialized to travelStep18a , which makes x :NextStep be travelStep18b ;

- ■ the first time through the repeat loop, result is set to the sum of result (0), the cost of x ($321.00), and the cost of the :DestinationLodgingStay of the current step ( lodgingStay18a ) ($124.75); x is then set to travelStep18b ;
- ■ the next time through, because x ( travelStep18b ) has no following step, the loop is broken and the sum of result ($445.75) and the cost of x ($321.00) is returned.

As a result, a grand total of $766.75 is taken to be the :TotalCost of trip18 .

## 8.4 BEYOND THE BASICS

The trip planning example considered here is typical of how frame systems have been used: Start with a sketchy description of some circumstance and embellish it with defaults and implied values. The IF-ADDED procedures can make updates easier and help to maintain consistency; the IF-NEEDED procedures allow values to be computed only when they are needed. There is a tradeoff here, of course, and which type of procedure to use in an application will depend on the potential value to the user of seeing implied values computed up front versus the value of waiting to do computation only as required.

## 8.4.1 Other Uses of Frames

There are other types of applications for frame systems. One would be to use a frame system to provide a structured, knowledge-based monitoring function over a database. By hooking the frames to items in a database, changes in values and newly added values could be detected by the frame system, and new frame instances or implied slot values could be computed and added to the database, without having to modify the DBMS itself to handle rules. In some ways, this combination would act like an expert system. But database monitors are probably more naturally thought of as object-centered (generic frames could line up with relations in the schema, for example), in which case a frame representation is a better fit than a flat production system.

Other uses of frame systems come closer to the original thinking about psychologically oriented recognition processes espoused by Minsky in 1975. These include, for example, structuring views of typical activities of characters in stories. The frame structures for such activities have been called scripts , and have been used to recognize the motivations of characters in the stories and set up expectations for their later behavior. More general commonsense reasoning of the sort that Minsky envisioned would use local cues from a situation to suggest potentially relevant

frames, which in turn would set up further expectations that could drive investigation procedures.

Consider, for example, a situation where many people in a room were holding what appeared to be wrapped packages, and balloons and cake were in evidence. This would suggest a birthday party, and prompt us to look for the focal person at the party (a key slot of the birthday party frame) and to interpret the meaning of lit candles in a certain way. Expectations set up by the suggested frames could be used to confirm the current hypothesis (that this is a birthday party). If they were subsequently violated, then an appropriately represented 'differential diagnosis' attached to the frame could lead the system to suggest other candidate frames, taking the reasoning in a different direction. For example, no candles on the cake and an adult focal person or persons could suggest a retirement or anniversary party.

## 8.4.2 Extensions to the Frame Formalism

As with other knowledge representation formalisms, frame systems have been subject to many extensions to handle ever more complex applications. Here we briefly review some of these extensions.

Other Procedures An obvious way to increase the expressiveness and utility of the frame mechanism is to include other types of procedures. The whole point of object-oriented reasoning is to determine the sort of questions appropriate for a type of object and to design procedures to answer them. For trips, for example, we have only considered two forms of questions, exemplified by 'What is the total cost of a trip?' (handled by an IF-NEEDED procedure) and 'What should I do if I find out about a new leg of a trip?' (handled by an IF-ADDED procedure). Other questions that do not fit these two patterns are certainly possible, such as 'What should I do if I cancel a leg of a trip?' (requiring some sort of 'if-removed' procedure), 'How do I recognize an overly expensive trip?' (along the lines of the birthday party recognition example), or 'What do I need to look out for in an overseas trip?' and so on.

Multiple Slot Fillers In addition to extending the repertoire of procedures attached to a frame knowledge base, we can also expand the types of slots used to express parts and features of objects. One obvious extension is to allow sets of frames to fill slots. Procedures attached to the slot could then operate on the entire set of fillers, and constraints on the cardinality of these sets could be used in reasoning, as we will see in the description logics of Chapter 9. One complication this raises concerns inheritance: With multiple slot fillers, we need to know whether the fillers of a slot given explicitly should or should not be augmented by other fillers through inheritance.

Other Slot Facets So far, we have seen that both default fillers and procedures can be associated with a slot. We can imagine dealing with other aspects of the relationship between a slot and a frame. For example, we might want to be able to insist that instances of a generic frame provide a filler of a certain type (or perhaps check the validity of the provided filler with a procedure), rather than being merely a default. Another possibility is to state preferences we might have regarding the filler of a slot. Preferences could be used to help select a filler among a number of competing inherited values.

Metaframes Generic frames can sometimes usefully be considered to be instances of higher-level metaframes. For example, generic frames like CanadianCity and NewJerseyCity represent a type of city defined by a geographic region. So we might think of them as being instances (not specializations) of a metaframe like GeographicalCityType , and have something like this:

```
( GeographicalCityType < :IS-A CityType > < :DefiningRegion GeographicalRegion > < :AveragePopulation NonNegativeNumber > . . . )
```

An instance of this frame, like CanadianCity , would have a particular value for the :DefiningRegion slot, namely canada . The filler for the :AveragePopulation slot for CanadianCity could be calculated by an IF-NEEDED procedure, by iterating through all the Canadian cities. Observe that individual cities themselves do not have a defining region or an average population, so we need to ensure that frames like toronto do not inherit these slots from CanadianCity . The usual way this is done is to distinguish the 'member' slots of a generic frame, which apply to instances (members) of the frame (like the :Country of a CanadianCity ), from the 'own' slots of the frame, which apply to the frame itself (like the :AveragePopulation of CanadianCity ).

## 8.4.3 Object-Driven Programming with Frames

Frame-structured knowledge bases are the first instance we have seen of an object-oriented representation. Careful attention to the mapping of generic frames to categories of objects in a domain of interest can yield a simple declarative knowledge base, emphasizing taxonomies of objects and their structural relationships. However, as we have seen, attached procedures can be a useful adjunct to a pure object-oriented representation structure, and in practice, we are encouraged to take advantage of their power to build a complex, highly procedural knowledge base. In this

case, what is known about the connections among the various symbols used is expressed through the attached procedures, just as it was in the procedural and production systems of previous chapters. Although there is nothing intrinsically wrong with this, it does mean moving away from the original declarative view of knowledge-taking the world to be one way and not another-presented in the first chapter.

The shift to a more procedural view of frames moves us close to conventional object-oriented programming (OOP). Indeed, frame-based representation languages and OOP systems were developed concurrently, and share many of the same intuitions and techniques. A procedural frame system shares the advantages of a conventional OOP system: Definition is done primarily by specialization of more general classes, control is localized, methods can be inherited, encapsulation of abstract procedures is possible, and so on. The main difference is that frame systems tend to have a centralized, conventional control regime, whereas OOP systems have objects acting as small, independent agents sending each other messages. Frame systems tend to work in a cycle: Instantiate a frame and declare some slot fillers, inherit values from more general frames, trigger appropriate forward-chaining procedures, and then, when quiescent, stop and wait for the next input. OOP systems tend to be more decentralized and less patterned. As a result, there can be some applications for which a frame-based system can provide some advantages over a more generic OOP system, for example, in the style of applications that we touched on earlier. But if the primary use of a frame system is as an organizing method for procedures, this contrast should be examined carefully to be sure that the system is best suited to the task.

In Chapter 9 we will continue our investigation of object-oriented knowledge representation, but now without procedures, in a more logical and declarative form.

## 8.5 BIBLIOGRAPHIC NOTES

A collection of papers about frames and other structured representations was edited by Bobrow and Collins [31]. The key concepts of frame representations are generally credited to a seminal paper by Minsky [292], although many of the ideas were in the air and pursued by others in the early 1970s. FRL [356] was one of the first implemented reasoning systems to be based on the frames idea and procedural attachment. In some respects, the apotheosis of frame systems was KRL [32], a very ambitious effort based, among other things, on insight into the use of descriptions in natural language. Scripts [366] were an attempt to apply the idea of frames to natural language story understanding.

Frame-style representations eventually found their way into the commercial arena in systems like KEE [3, 127].

For a critique of frames and the difficulty of providing a logical semantics for framelike languages, see Hayes [182].
