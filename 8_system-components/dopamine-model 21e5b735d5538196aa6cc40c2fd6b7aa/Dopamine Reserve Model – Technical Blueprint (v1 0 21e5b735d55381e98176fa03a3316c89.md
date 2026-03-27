# Dopamine Reserve Model – Technical Blueprint (v1.0)

Abstract: The blueprint outlines a system to integrate dopamine-related research into five key functions: calculating a Daily Dopamine Reserve Score, identifying impactful habits, providing micro-intervention coaching, forecasting recovery, and simulating scenarios. It emphasizes data flow, unique identifiers, and evidence-based logic while addressing overlaps and gaps in existing data assets.

**Purpose:** Design a cohesive system that translates **The Reset Order**’s research corpus into five integrated jobs: **(A)** *Daily Dopamine Reserve Score*, **(B)** *Big-Impact Habit Radar*, **(C)** *Just-in-Time (JIT) Micro-Intervention Coach*, **(D)** *Recovery Forecast & Bedtime Plan*, and **(E)** *Scenario Sandbox* (single-day what-if simulator). This blueprint consolidates existing data assets and models into a minimal viable product (MVP) with a clear data flow, unified identifiers, and evidence-backed logic.

*Figure 1: **Data Flow Diagram.** User inputs (self-reports, wearables) feed a central dopamine **Simulator**, which updates the **State Variables + Event Ledger**. The simulator computes a **Daily Reserve Score** (Job A) and drives the **Habit Impact Radar** (Job B) by aggregating ledger events. The simulator also triggers the **Micro-Coach (SAGE)** rules engine for just-in-time tips (Job C). A **Recovery Forecast** projects the reserve trajectory, informing a **Bedtime Plan** (Job D). The **Scenario Sandbox** (Job E) uses hypothetical inputs through the same simulator to output a simulated outcome. Dashed arrows show the hypothetical path for scenario testing.*

1. **Data Assets Mapped to Key Jobs (Matrix)**

We map each research asset to the five jobs, revealing overlaps and gaps:

- **Variable Library v1.0 (50 State Variables):** Provides quantifiable measures of internal state, behavior, and environment. These variables primarily support **Job C** (Micro-Coach triggers via SAGE rules) and partially **Job B** (Habit Radar context). For example, daily *Mood* and *Stress* ratings (Internal State domain) trigger interventions (Rules 1 & 2 in SAGE) and also contextualize habit impacts. Some variables (e.g. *Evening Screen Time*, *Social Interaction Time*, *Daily Step Count*) are used in **Jobs C** and **D** (e.g. digital detox reminder rule for bedtime). **Redundancy:** Certain behaviors are captured both as continuous variables and as ledger events. *Afternoon Caffeine Dose* (variable #32) vs. *caffeine intake event* (ledger) is one such overlap. We will resolve this by using only ledger events for acute actions and reserving state variables for broader trends. **Missing Pieces:** A few important dopamine factors lack direct measurement (as noted in the Variable Library’s gap memo). For instance, *Receptor Sensitivity* or *Baseline Dopamine Tone* isn’t explicitly measured, yet these influence recovery dynamics (we flag this as an assumption: ❓ *assuming baseline tone is uniform across users due to lack of direct sensor*).
- **Molecule Ledger & Recovery Equation:** The ledger logs discrete dopaminergic events with estimated dopamine delta (Δ in nmol) and evidence grade. This is the backbone of **Job A** (computing the Daily Reserve Score by summing net Δ) and **Job E** (simulating what-if sequences). **Job B** uses the ledger history to identify which events had the largest positive or negative impacts (e.g. frequent -30 nmol dips from all-nighters vs. +15 nmol spikes from dancing). **Job D** uses the *Recovery Equation* to forecast how today’s events (ledger entries) will decay or carry over by bedtime. **Redundancy:** Some ledger events overlap with state variables (e.g. *sedentary 8h* vs. *Step Count*); in v1 we avoid duplicate tracking by letting one source dominate. **Missing:** The current ledger doesn’t explicitly log *micro-interventions* (the quick exercises or reframes). We will treat those as distinct intervention events so their effects (likely small, short-term boosts) can be logged and evaluated in future versions (added to backlog).
- **Coefficients & Compounds Library:** Quantifies effect sizes for behaviors and substances (coefficients.csv) and details pharmacokinetics for compounds (onset, half-life, mechanism). These values feed **Job A** calculations (adding each event’s Δ to the dopamine reserve) and shape **Job D/E** predictions (via half-life decay of compounds). For instance, the +10 nmol from 30 min of moderate exercise or -5 nmol per hour of excess screen time are used to update the reserve level. The compounds library also informs **Job C** in suggesting biochemical interventions; e.g. knowing *L-Tyrosine* is a dopamine precursor (with onset ~1h, half-life ~3h) might lead the coach to recommend it if diet lacks protein (though not in MVP rules yet – flagged for future). **Redundancy:** Some behaviors appear both in the coefficients table and variable list (e.g. “Meditation 20 min +8” is in coefficients and *Meditation Time* is a variable). For MVP, we rely on the coefficients for acute effects and use the variable for user self-tracking/trends. **Missing:** Certain interventions (like specific supplements or less common habits) might not be in the library yet, but the architecture can accommodate new entries as they emerge (via the versioned YAML mechanism).
- **SAGE Rule Stubs:** Predefined situation-action rules trigger targeted **Job C** micro-interventions. These rules primarily consume **state variables** (e.g. *mood*, *stress*, *evening_screen_time*, *social_time*) and contextual events (like *focus_session_start*). They produce **intervention suggestions** as output. The current stub set covers: low mood + low activity → suggest walk; high stress → breathing exercise; excessive evening screen → digital detox prompt; low social time → reach out suggestion; focus start → enable do-not-disturb. These directly implement parts of **Job C** and indirectly support **Job D** (the bedtime digital detox rule triggers at night). **Redundancy:** The rule conditions sometimes overlap with what the Habit Radar might reveal (e.g. if *Evening Screen Time* is consistently high and hurting sleep, both the radar and a SAGE rule would point it out). We accept this redundancy for now, as one is proactive (rule-based) and the other reflective (analysis). **Missing:** Rules for scenarios like *dopamine reserve dangerously low midday* aren’t explicitly in stubs; we will add a threshold-based rule (e.g. if reserve <30% at noon, prompt a recovery micro-break – see threshold logic in section 3).
- **Validation Protocol:** While not a user-facing feature, it maps model outputs to real-world measures (e.g. correlating daily reserve % with plasma HVA/DOPAC and subjective vitality). It underpins **Job A** (ensuring the Reserve Score is meaningful) and guides improvements for **Job D/E** (by checking if model dips align with poor sleep or stress). **Redundancy:** Some state variables in the protocol (PANAS mood, fatigue, stress questionnaires) overlap with our daily measures – reinforcing their relevance but also indicating where simpler proxies are acceptable. **Missing:** No direct mapping of reserve to long-term outcomes yet (e.g. productivity or clinical symptoms) – an area for future validation studies (see Backlog).

**Summary Matrix:** Each asset contributes to multiple jobs. By consolidating overlapping measures (preferring the most direct source of truth for each factor) and noting unmeasured influences (receptor sensitivity, baseline dopamine tone, etc.), we ensure all five jobs have the necessary inputs. The matrix below highlights primary contributions (●) and secondary (○):

| **Asset** | **Job A: Daily Score** | **Job B: Habit Radar** | **Job C: Micro-Coach** | **Job D: Forecast/Bed** | **Job E: Sandbox** |
| --- | --- | --- | --- | --- | --- |
| Variable Library (State) | ○ (contextual inputs) | ○ (habits context) | ● (trigger conditions) | ● (bedtime triggers) | ○ (for scenario setup) |
| Event Ledger (Dopa Δ) | ● (core input sum) | ● (impact analysis) | ○ (interpreted by rules) | ● (decay calc) | ● (simulated events) |
| Coefficients & Compounds | ● (Δ magnitudes) | ● (rank habit impact) | ○ (inform suggestions) | ● (half-life decay) | ● (simulate chem. effects) |
| SAGE Rules (Interventions) | ○ (affects next score) | ○ (if habits flagged) | ● (real-time coach) | ● (night routine rule) | ○ (N/A in sim v1) |
| Validation Protocol | ● (calibrate scale) | ○ (interpret patterns) | ○ (ensure helpful) | ○ (check model accuracy) | ○ (validate sim) |

*Legend:* ● primary role, ○ secondary/supporting role.

1. **Canonical ID System (MECE Taxonomy)**

To avoid naming collisions and enforce a **Mutually Exclusive, Collectively Exhaustive (MECE)** identifier scheme, we assign each variable, event, compound, and intervention a unique **canonical ID**:

- **State Variables (Internal & Contextual):** Use the prefix SV followed by a 2-digit number. We derived these from the Variable Library’s original IDs 1–50. E.g. *Mood (Positive Affect)* becomes SV01_Mood, *Daily Step Count* becomes SV13_Steps. This preserves the library ordering but makes it clear these are state metrics.
- **Dopamine-Relevant Events (Ledger Entries):** Use prefix EV with a short descriptor. We base these on the coefficients table’s variable_id strings, standardized to avoid overlaps with state names. For example, EV_caffeine100 for a 100 mg caffeine intake, EV_sleep_depr for an all-nighter, EV_exercise_mod for moderate exercise. If multiple events relate to one activity (e.g. different intensities of exercise), each gets a distinct ID (EV_exercise_mod, EV_exercise_HIIT, etc.). Directional suffixes (_inc/_dec) are avoided because the sign is inherent in the effect size.
- **Compounds (Supplement/Drug Entries):** Use prefix CP and a concise name. E.g. L-Tyrosine becomes CP_tyrosine, Caffeine as CP_caffeine. If a compound also appears as an event (intake), we differentiate: the *compound* ID refers to its profile (mechanism, half-life), while the *event* ID refers to a logged dose. (In this case CP_caffeine and EV_caffeine100 are linked – see traceability – but not colliding).
- **Interventions (Micro-Coach Actions):** Use prefix IN with a short verb-noun. E.g. IN_walk15 for “suggest 15 min walk”, IN_breath5 for “5 min deep breathing”, IN_detox30 for “30 min screen detox”. These correspond to SAGE actions. Even scheduled prompts (like bedtime reminder) get an ID (IN_screen_off). Interventions often map to generic types (walk, breath, etc.), so IDs ensure we count them distinctly in logs.

This canonical scheme yields human-readable IDs that indicate the type (SV, EV, CP, IN) and ensure no two items share an ID. The naming is **collectively exhaustive** in covering all entities in our model and **mutually exclusive** by construction (different prefixes for different categories). For example, “caffeine” appears as SV32_CaffeineDose (user’s daily intake metric), EV_caffeine100 (a logged event of consuming 100 mg), and CP_caffeine (the compound profile) – each context clearly distinguished.

To illustrate, see **Appendix A: canonical_variables.csv** for a harmonized list of MVP items and their IDs (state variables, events, compounds, interventions). Any duplicates in original naming (e.g. “social_interaction” as a variable vs. event isolation) have been resolved by context-specific labels. We also enforced *one name per concept* – e.g. what was “sedentary time” vs “physical inactivity” is unified as EV_sedentary_day. This MECE taxonomy will streamline data merges and rule definitions (e.g. SAGE rules will refer to SV01_Mood < 3 or trigger IN_walk15 by ID, leaving no ambiguity).

*(See Appendix A for the full canonical ID mapping.)*

1. **Dopamine Reserve Equation – Model Selection & Thresholds**

We choose a **half-life decay model** for dopamine reserve recovery, in preference to a linear “proportional drift.” The half-life model treats the reserve like a decaying reservoir where any deviation (spike or dip) exponentially returns toward baseline with a fixed *half-life*. This approach mirrors pharmacokinetics and aligns with how neurotransmitter levels normalize: e.g. dopamine released from a big reward will roughly halve after a certain time if no further activity. **Rationale:** It handles diminishing returns naturally – large spikes don’t lead to prolonged super-elevations; they taper off exponentially. A proportional linear drift (constant rate) was considered, but it risks under/overshooting – it would return to baseline at the same absolute speed regardless of current level, potentially hitting zero or overshooting baseline if not carefully bounded. The half-life model inherently slows as it approaches baseline, offering stability.

**Recovery Curve:** We assume a baseline reserve of 100% (fully replenished). When events occur, they push the reserve up or down by their Δnmol effect. Subsequently, the reserve converges back to baseline exponentially. For MVP, we set an initial global half-life (e.g. ~2 hours for positive spikes to decay halfway, and similarly for recovery from dips). **Cofactors and Receptor Gains:** These modifiers tune the curve per user context:

- *Cofactors* (like diet, sleep, micronutrients) can accelerate or slow recovery. For instance, if CP_iron (iron levels) or CP_tyrosine (precursor availability) is high, the model could shorten the half-life for dips (meaning the user recovers faster from depletion because their brain can synthesize dopamine readily). Conversely, deficiencies lengthen the half-life (sluggish recovery). ❓ *Assumption:* For v1, we assume normal nutrition; cofactor effects are stubbed as constants. But the hooks are in place to adjust the decay rate if data on diet/supplements is available.
- *Receptor Gain (Sensitivity):* Prolonged high dopamine can lead to receptor down-regulation (tolerance), effectively reducing the “gain” – so even if reserve is high, the subjective effect might be blunted. We model this as a modifier on the *impact* of reserve levels on mood/energy (rather than on the biochemical reserve itself). E.g. a user with chronic overstimulation might have a 0.8× multiplier on all positive Δ effects (and perhaps a slower decay upward). Conversely, someone who recently detoxed (high receptor availability) might feel a bigger boost from small spikes (we’d increase their effective Δ or reduce half-life to extend the benefit). As a simplification, receptor sensitivity is represented by a factor r_gain (default 1.0). Certain ledger events imply receptor changes – e.g. EV_heavy_thc (chronic cannabis use) is logged as a persistent -20 nmol offset likely due to receptor downregulation; in the model we treat that as lowering baseline until the user abstains for a period. If the user stops (event EV_thc_withdraw), we might slowly restore r_gain. These dynamics will be refined, but the architecture supports a per-user r_gain that multiplies the net Δ.

**Chosen Model Equation:** ΔReserve% over time = - *k* × (Reserve% - 100) + ∑(event spikes). Without events, the reserve follows Reserve(t) = 100% - (100% - R0) * 2^(-(t - t0)/T_half) (exponential decay to 100). When an event occurs, we add its immediate Δ to the current reserve (bounded 0–120% to avoid unrealistic overshoots). This model intuitively yields a curve: **spike → decay → recovery**.

*Figure 2: **Dopamine Reserve State Transitions.** A conceptual single-day simulation: Starting ~60%, a **Morning Spike** (e.g. caffeine + exercise) raises reserve near 80%. The level then **decays** exponentially (half-life ~4h assumed here) toward baseline. An **Afternoon Boost** (e.g. social reward or meditation) adds a secondary bump. By late day, lack of new inputs leads to an **Evening Low** (~50%). During sleep (minimal stimulation), the reserve **recovers** toward baseline (here reaching ~80% by next morning, assuming incomplete recovery due to a deficit). Thresholds for interventions (dotted line ~30%) are set where performance noticeably suffers.*

**Threshold Logic for SAGE Interventions:** We define threshold triggers to prompt Job C interventions when the reserve or related metrics hit certain limits:

- If **Dopamine Reserve % drops below 30%** (critical depletion) at any point, the system will trigger an urgent micro-intervention. For example, if at 3 PM Reserve = 28%, it might push a notification: *“Energy critically low – try a 2-min cold exposure or quick dance to boost dopamine.”* The 30% threshold is chosen because extreme events like an all-nighter or major stressor can drop reserves by ~30 nmol (out of ~100), correlating with pronounced fatigue and dysphoria. Intervening before it goes lower prevents hitting “zero motivation.” This threshold can be adjusted per user (if data shows their critical point is different).
- **Rapid decline triggers:** If reserve falls >20% within an hour (even if above 30% absolute), it may indicate a crash (e.g. post stimulant spike). We set a rule to trigger a stabilizing intervention (like IN_physical_spark or a nutrient suggestion) to soften the crash.
- **Contextual thresholds:** The SAGE rules from the stubs already implement some – e.g. *stress_level > 7* triggers breathing. We integrate reserve-aware logic by linking high stress + low reserve as a combined trigger (since high stress accelerates dopamine depletion). For bedtime (Job D), if predicted reserve by day-end <50%, the Bedtime Plan will specifically recommend recovery actions (gentle stretching, protein snack, etc.) to facilitate overnight replenishment.
- **Hysteresis and Cooldowns:** To avoid spamming, once a threshold-triggered intervention fires, we impose a cooldown (e.g. no repeat for 2 hours or until reserve rises 10%). This ensures we don’t over-coach in unstable periods.

All these thresholds tie back to evidence: e.g. reserve <30% roughly corresponds to **≥2** major draining factors in a day (like poor sleep and high stress together). By adjusting these with user feedback and validation data (targeting subjective vitality correlations), we’ll refine when exactly to trigger help versus let natural recovery occur.

1. **Minimal Viable Variables & Events (MVP Scope)**

To keep v1 lean, we identified the **minimal set** of inputs (variables/events) required for acceptable accuracy across Jobs A–E:

- **Core State Variables (MVP):** We selected ~10 out of 50 that have the highest impact on dopamine dynamics or are needed for SAGE rules. These include: **Mood** (SV01_Mood) and **Stress** (SV02_Stress) – to gauge subjective state and as pre/post outcome markers for reserve validity; **Sleep Duration** (SV10_SleepHours) – sleep is a major modulator of dopamine; **Daily Steps / Physical Activity** (SV13_Steps) – proxy for exercise and anti-sedentary effect; **Afternoon Caffeine Dose** (SV32_CaffDose) – key habit affecting reserve; **Evening Screen Time** (SV19_ScreenMin) – impacts sleep and reserve recovery; **Social Interaction Time** (SV22_SocialHr) – social reward or isolation factor; **Meditation Time** (SV31_Meditation) – restorative activity; **Alcohol Use** (SV30_Alcohol) – because next-day hangover effect is significant (even if optional for non-drinkers, logging at least occurrences is important). These cover the major domains: sleep, physical, chemical, emotional, social. Other variables from the original list are nice-to-have but not mandatory for simulation (e.g. *Heart Rate Variability*, *Locus of Control* are informative but not directly altering dopamine in our model; they can be added later for personalization).
- **Key Ledger Events (MVP):** Many events in the coefficients table are tied to the above variables. For MVP, we include events that correspond to *acute changes* a user might log or that we can infer from sensors:
    - **Sleep-related:** EV_sleep_hr (+10 nmol per hour sleep) and EV_sleep_depr (-30 for all-nighter). We won’t require the user to log these; we infer from sleep duration – if <3h, we treat it as EV_sleep_depr, otherwise use hours.
    - **Exercise/Activity:** EV_exercise_mod (+12) and EV_sedentary_day (-8 if <some step threshold). Rather than separate moderate/HIIT events, we use one generic positive activity event triggered if steps > X or a workout is logged, and a sedentary penalty if steps < Y.
    - **Substances:** EV_caffeine100 (+2 per 100mg), possibly repeated doses; EV_alcohol_drink (+8 acute but leads to EV_hangover -10 next morning for >2 drinks); we include a placeholder for nicotine (EV_nicotine +10 per cigarette, EV_nicotine_wd -12 overnight withdraw) but if our target users are knowledge workers, nicotine might be optional. **Compounds** like supplements are optional – v1 supports caffeine (as a compound and event) since it’s common; others (tyrosine, etc.) can be logged but are not core.
    - **Psychosocial:** EV_acute_stress (-10 for an incident like an argument), which could be user-logged via a quick EMA (“Had a high-stress event? yes/no”); EV_chronic_stress (-20 per high-stress day – this we might indirectly apply if daily stress rating >7); EV_social_time (+10 for quality social hour) and EV_isolation (-15 for a zero-social day). These ensure the radar and simulator capture the critical social factors.
    - **Hedonic activities:** To keep it minimal, we include just a couple: EV_meditation (+8) since we have a variable tracking it, and maybe EV_music or EV_laughter (+5 each) as examples of quick boosters. These are optional logs (user can indicate “listened to music” or the app detects via Spotify integration in future).
    - **Micro-interventions:** Each IN_* suggestion, when executed by the user, could be logged as a small event (e.g. EV_cold_shower +10 if they did a cold exposure, or EV_breathing +5 for a breathing exercise, based on limited evidence). In MVP, we won’t auto-calc their effect in the reserve (to avoid double-counting mood improvements), but we keep the hook open. The focus is on Jobs C & D delivering those, rather than their direct ledger impact.

**Optional Sensors vs Complexity:** We deliberately *exclude* some variables that add complexity for marginal gain:

- **Biometric sensors** like *HRV (Heart Rate Variability)* or *Resting Heart Rate* – these correlate with stress and fatigue, but our model already uses stress surveys and sleep, which capture the major effects. Including HRV might refine things but needs hardware and complicated interpretation, so it’s optional (value-added for later versions when aiming for precision or biofeedback loops).
- **Cognitive tests** (Focused Attention, etc.) – these would validate outcomes rather than feed the model. They’re better used to evaluate Job A’s efficacy (as in the Validation Protocol) than to drive the simulation. So they’re not needed in real-time operation.
- **Dietary details** beyond caffeine/alcohol – e.g. tracking *Added Sugar* or *High-fat diet* (which had a -25 chronic effect) could improve accuracy for certain users, but it’s hard to log every meal in an MVP. We rely on indirect measures (energy level, weight over time maybe) and consider diet interventions later. Users extremely interested could manually log EV_high_fat_meal events, but it’s not required.
- **Psychological scales** (self-efficacy, locus of control) – these are more traits than states. They are valuable for personalization (someone with high resilience might recover faster?), but not directly needed per day. We assume average values in the model (❓ *assuming no extreme trait that alters dopamine processing in v1*). These remain in the background (perhaps collected in onboarding) but not active in daily simulation.

Thus, the MVP can run with everyday data most users can reasonably provide: basic wearable metrics (steps, sleep), a few quick self-reports (mood, stress, caffeine), and automatic event capture from phone use (screen time). This minimal set has been chosen to **cover all five jobs** with acceptable accuracy:

- Job A’s Reserve Score will reflect at least the big movers (sleep, exercise, caffeine, stress).
- Job B’s Radar will highlight, for example, “Poor Sleep” and “Chronic Stress” as top negatives, and “Exercise” or “Social time” as positives, because those are captured.
- Job C’s Coach has enough signals to address common low-agency scenarios (tired -> suggests walk, stressed -> breathing, evening -> reduce screen, etc.).
- Job D’s Forecast uses current reserve and knows upcoming night factors (if screen time is high, if user plans low sleep) to adjust the bedtime plan (like suggesting an earlier wind-down if reserve is low).
- Job E’s Sandbox allows simulation of changes in those key inputs (e.g., *What if I sleep 8h instead of 5h?* or *What if I skip caffeine?*) which are among the most frequent “what-if” questions and are supported by the included events.

Anything beyond these adds complexity for diminishing returns at this stage. We will, however, note in the backlog which optional data streams could significantly enhance accuracy if integrated (e.g. continuous stress monitoring via HRV might catch unreported stress events).

1. **Traceability Matrix (Feature → Formula, Inputs, Outputs, Evidence, Open Q’s)**

Each MVP feature (Jobs A–E) is traced to the underlying model components to ensure transparency and testability. Below we enumerate the features and link them to formulas, input sources, output format, evidence strength, and remaining questions:

1. **Daily Dopamine Reserve Score**
- **Formula/Model:** Cumulative sum of event impacts (∑ Δnmol from EV_*) integrated over the day, minus exponential decay toward baseline. Mathematically: Reserve_end = 100% + ∑ Δ_event * r_gain * exp(-Δt/T_half) applied for each event in chronological order. We initialize each morning’s reserve at a percentage based on prior night’s recovery (which in turn depends on sleep hours and prior depletion).
- **Key Inputs:** Event Ledger entries (sleep, exercise, caffeine, etc.), plus any persistent modifiers (if chronic stress or chronic interventions apply an ongoing offset). No single state variable is directly in the formula, but state variables often generate ledger events (e.g. low steps triggers EV_sedentary_day).
- **Output:** A percentage (0–100%) or score (0–10 scale) representing remaining dopamine “reserve” at end-of-day (or current moment). We display it as e.g. “Today’s Dopamine Reserve: 67%” along with a trend arrow vs. yesterday.
- **Evidence Grade:** **B** – It’s a synthesized proxy, not directly measurable, but supported by convergent data. The mapping of certain events to % changes has A-level evidence (e.g. sleep loss impact, exercise boost). The overall combination model is theoretical but is being validated (pilot study targeting r ≥ 0.4 correlation with vitality). We treat evidence as Grade B for now (good supporting data, needs more validation as a whole).
- **Open Questions:** How to personalize the baseline? (Do we calibrate 100% for each user via a good-rest day or lab measure?); How do unlogged factors (e.g. mild stress not captured) affect accuracy?; Should we incorporate circadian rhythm (e.g. natural afternoon dip independent of events)? For now, baseline is fixed and circadian effects are implicit in typical behavior patterns – flagged to test if adding a midday dip improves correlation.
1. **Big-Impact Habit Radar**
- **Algorithm:** Analyze the Event Ledger over a rolling window (e.g. past 2 weeks) to identify which events or behaviors most significantly correlate with dopamine reserve changes. This can be as simple as summing total Δnmol by event type or using multiple regression to find top predictors of low reserve days. For MVP, a rank ordering by net impact (frequency × mean Δ) suffices: e.g. “**Biggest Drains:** 1) Chronic stress -20×5 days, 2) Screen time -5×14 hours; **Biggest Boosts:** 1) Exercise +12×8 sessions, 2) Social time +10×6 days”.
- **Inputs:** Historical ledger (events with their IDs and Δ values). Also user’s state variable trends for context (e.g. consistently low mood might be explained by those drains).
- **Output:** A simple visualization or list of top 3 habits that improve or reduce the reserve most. Possibly presented as a “radar” chart or just bullet list in-app: e.g. “Exercise +96 nmol total (High positive impact), Sleep Loss -90 nmol (High negative impact)”, etc. Could be weekly feedback or on-demand.
- **Evidence Grade:** **A/B** – The specific numeric contributions come from our coefficients (many are A-grade evidence per literature). The act of attributing cause is a bit heuristic (Grade B) because correlation ≠ causation; however, since our model is causal (we assign those Δ), the attribution is reasonable. Still, user-specific variation means we present these as guidance (“likely contributors”) rather than absolute fact.
- **Open Questions:** How to handle overlapping factors (e.g. *poor sleep and high screen time often co-occur – both get blame*). Also, what about unmeasured habits? If something critical isn’t in our model, it won’t show up – risk of false security. We plan to allow users to give feedback (“my diet affects me but not shown”) to iteratively improve the model’s scope.
1. **JIT Micro-Intervention Coach**
- **Mechanism:** A rules engine (SAGE) continuously monitors key state variables and events against triggers. When a rule condition is met, it selects a micro-intervention (IN_*) from the library and prompts the user. The *threshold logic* includes absolute checks (like reserve <30%, stress >7) and pattern checks (evening approaching with high screen use, etc.). Formally, each rule is an IF/THEN: e.g. IF SV01_Mood <3 AND SV13_Steps <5000 THEN action = IN_walk15. The reserve model itself can inject triggers (e.g. if predicted 5 PM reserve <40%, it could set low_reserve_alert = TRUE which a rule picks up).
- **Inputs:** Real-time state variable readings (from periodic EMA or sensors) – Mood ratings, Stress level, Fatigue (if any), plus event context (time of day, recent events). The reserve percentage can be treated as an input too. SAGE uses the **current state** context more than historical.
- **Output:** Intervention suggestions delivered as app notifications or in-app cards. Each suggestion has a brief description, e.g., *“Mood is low. Try a 15-min walk to boost dopamine.”* The user can accept or dismiss. Ideally, the coach records whether the user followed through (to log a corresponding event for learning).
- **Evidence Grade:** **A** for most rules content – each micro-intervention is evidence-informed (exercise improves mood, breathing calms stress, reducing screen time improves sleep). We cited primary literature in the rule rationale. The logic that the *coach can increase daily agency* has preliminary support in pilot tests (Hero Hypotheses in the Starter Kit showed improved Agency ratings with these moves). However, real-world adherence and efficacy will need testing (so overall system effectiveness is B until more user-study data accumulates).
- **Open Questions:** Personalization – do all users get the same thresholds and suggestions or do we adapt (some may find walks more effective than breathing, etc.)? Also, how to avoid intervention fatigue – what is the optimal frequency and framing? These will be refined via user feedback. Additionally, integrating the micro-interventions’ dopamine effect back into the model (closing the loop) is an open task – currently we assume they help subjectively but we don’t yet add +nmol except in evaluation.
1. **Recovery Forecast & Bedtime Plan**
- **Model:** Using the current reserve level and pending evening factors, we forecast the reserve trajectory into the night and predict next morning’s reserve. Essentially, we continue the decay curve from now through the night, adding expected events: we always include a “sleep” event based on the user’s typical or planned bedtime/wake time. If the user’s **Bedtime Plan** includes interventions (like no screens after 10 PM, a protein snack, meditation), we model their effects (reduced negative impact or slight positive). The forecast might produce: *“If you follow the plan, you’ll recover to ~85% by morning. Without it, projected ~70%.“*
- **Inputs:** Current Reserve % (from Job A’s model at forecast time, e.g. 9 PM); State variables like *Evening Screen Time* (if already high, it’s a bad sign) and *Fatigue level*; Planned sleep duration (user could input or system assumes typical). Also any known upcoming events (did the user have caffeine late? That could reduce sleep quality and thus forecast lower recovery).
- **Output:** 1) A **Recovery Forecast** percentage for next morning (with and without suggested actions), 2) A **Bedtime Plan** – a short checklist of what to do before bed to maximize recovery. For example: “**Bedtime Plan**: 1) Disconnect from screens now (to avoid -5 nmol hit), 2) Take 5 min breathing (to lower stress hormones), 3) Aim for 7.5h sleep (to regain +75 nmol). Forecast: ~90% reserve by morning if followed.” This is presented around bedtime.
- **Evidence Grade:** **B** – The components are evidence-based (screen time’s effect on sleep, sleep’s effect on dopamine). The forecast accuracy is speculative for now; evidence that we can predict next-day energy via these factors is promising (sleep and stress are strong predictors). But until we test forecast vs actual outcomes, we treat it as advisory (Grade B). The Plan suggestions themselves are A-grade (they align with sleep hygiene and recovery research).
- **Open Questions:** How to quantify combined effects? (We assume simple additive effects: e.g. no screens + good sleep = sum of their benefits). Interactions (e.g. a hot shower might only help if certain conditions) are ignored in v1. Also, compliance: Will users actually do the plan? If not, how to adjust the model next day (we may need to detect deviation, e.g. phone use detected despite plan, and adjust the reserve accordingly). We’ll gather data on plan adherence and refine suggestions that users actually follow.
1. **Scenario Sandbox (Single-Day Simulator)**
- **Function:** Allows a user to input a hypothetical day’s events (or adjust certain parameters) to see how it would impact their dopamine reserve. Under the hood, it’s the same simulation engine as Job A/ D, just with user-defined inputs. For example, a user could simulate *“What if I exercise in the morning and have no caffeine?”* – the sandbox will run the day timeline with EV_exercise_mod at 7 AM and omit any EV_caffeine events, then show the resulting reserve curve or score.
- **Inputs:** Either templated scenarios (e.g. “lazy Sunday vs. productive Monday”) or custom selections (sliders or checkboxes for key events: hours of sleep, # of coffees, exercise yes/no, stress level, etc.). For MVP, we can offer a few preset toggles: Sleep (poor/normal/great), Exercise (none/light/intense), Caffeine (none/normal/high), and see how combination changes output. The user’s baseline can be taken from their profile (e.g. if they usually drink 3 coffees, the “none” scenario is a significant change).
- **Output:** A comparative **reserve score or graph** for that hypothetical day. Possibly shown side-by-side with their actual recent day. E.g. “Scenario Result: 80% reserve with changes vs. 60% on a typical day.” We emphasize relative improvement. The output format might be textual summary (“Your energy at 6 PM would likely be much higher”) and/or a simple line chart of reserve over time (for the scenario vs actual).
- **Evidence Grade:** **C** – The scenario tool is an extrapolation. While each individual event effect is evidence-based (thus credible), combining them in a counterfactual scenario for a specific person is less validated. It assumes the model generalizes to unseen combinations (Grade C confidence until we gather user-specific validation). We will clearly label this as an experimental/planning tool. Over time, as we compare predicted vs actual when users try these changes, the evidence grade can improve.
- **Open Questions:** UX: How to make inputting scenarios simple on mobile (perhaps by using defaults and a few toggles rather than free text)? How to ensure users interpret the results appropriately (it’s not fate, just an estimate)? Also, should we incorporate randomness/variability (e.g. “there’s an 80% chance your reserve would be between X and Y” to convey uncertainty)? For now, we’ll provide point estimates with caveats. Another question: how to handle scenarios that go beyond one day (out of scope for v1, single-day only as specified).

The above traceability ensures each feature is grounded in known inputs and outputs. **Appendix B: minimal_coefficients.csv** lists the specific subset of coefficient values (Δ and half-lives) used in the MVP model, along with their evidence grade, so one can trace any number used in the code to its scientific source. This traceability table and appendices make it clear where data comes from and where our assumptions lie (flagged ❓ inline). Any formula or rule can be audited against these sources.

1. **High-Uncertainty Coefficients & Mitigation**

We identified coefficients in our model with high uncertainty (evidence grade C or D) that materially influence outputs, and propose quick research tasks to improve them:

- **Sedentary Penalty (EV_sedentary_day, -8 nmol, Grade C):** We use a rough estimate for the dopamine cost of prolonged inactivity. Given its moderate impact and prevalence (many users have long sitting hours), improving this is important. **Mitigation:** Conduct a literature review on physical inactivity and neurotransmitter levels (e.g. check if newer meta-analyses exist beyond the 2015 source). If evidence remains sparse, run a micro-study where a few users wear activity trackers and rate motivation/energy on high-sedentary vs low-sedentary days to calibrate this coefficient. This could elevate the evidence to B by grounding it in either literature or small-scale data.
- **Caffeine Withdrawal (EV_caffeine_wd, -5 nmol, Grade C):** Currently, if a regular caffeine user skips a day, we apply a -5 dip. This is based on one study; individual variability is high (some get headaches, others are fine). **Mitigation:** Quick desk research on caffeine withdrawal effects on mood/performance (to see if -5 nmol (~5% reserve) is reasonable). Possibly allow this coefficient to be user-specific (if a user reports strong withdrawal symptoms, mark their sensitivity higher). We could also log user mood on days they skip caffeine to adjust this value.
- **Boredom/Under-stimulation (EV_boredom, -5 nmol, Grade C):** We assume long periods of boredom drain reserve, but evidence is thin. Yet this factor could matter in scenario simulations (e.g. doing nothing all day might feel restorative or might actually lower mood). **Mitigation:** If feasible, implement an EMA when the app detects prolonged phone inactivity during the day, asking the user’s energy/mood. This can validate if “boredom” correlates with dips. Or find experimental studies on boredom and dopamine (perhaps via fMRI or brain stimulation research) to inform a better estimate or even decide if we should include this factor at all in v1.
- **Small Positive Acts (e.g. EV_pet_play +5, EV_goal_completion +5, Grade C):** These micro-uplifts (playing with a pet, completing a small goal) are nice-to-have in the model to encourage wholesome habits. However, their effect sizes are less certain and may clutter the radar with minor items. **Mitigation:** We might exclude these from calculations until stronger data is found (i.e. set them to 0 effect in MVP). Alternatively, keep them but label them as “experimental” – and use user feedback (did playing with your pet improve your mood?) to adjust. A fast research task is to see if any recent positive psychology experiments quantify the biochemical impact of these acts – if not, de-prioritize them in the model.
- **Compound Supplements (various, many Grade C/D):** The compounds library includes entries like herbal supplements, precursors, etc., often lower evidence. They don’t all affect the main simulation unless used. For example, *Rhodiola* or *Mucuna pruriens* might be listed with mood effects but evidence D. **Mitigation:** Since they’re not core to MVP, we isolate them – they won’t be counted unless the user explicitly logs taking them. Meanwhile, we maintain a *research backlog item* to update each compound entry as new trials come out (perhaps assign an intern or automated agent to monitor supplement research). For critical ones (maybe *Tyrosine* or *Vitamin D* if we consider them in future), we’d do a focused literature review or even partner with a lab for quick testing.

Each uncertain coefficient that we *do* include will be marked in the system (perhaps tagged “experimental” internally). Our Validation Protocol will also help here: by correlating model predictions with outcomes, we might spot if certain coefficients seem off (e.g. model consistently overestimates reserve for heavy gamers – maybe our video game +10 is too high, though that one was A-grade). Those findings will direct which values to refine first. Fast-follow studies (surveys, N=1 experiments, etc.) are planned to turn these C/D grades to B or better. **Prioritized examples:** Sedentary effect and caffeine withdrawal are high on the list due to commonality; boredom and minor positives are lower priority.

**Appendix A: canonical_variables.csv (Harmonized IDs for MVP)**

Below is the unified list of all **state variables**, **events**, **compounds**, and **interventions** included in the MVP, each with a canonical ID and description. (Each ID is unique; types distinguished by prefix.)

id,category,label,notes

SV01_Mood,State Variable,"Mood (Positive Affect)","Daily mood rating 1-10"

SV02_Stress,State Variable,"Perceived Stress Level","Daily stress rating 0-10"

SV10_SleepHours,State Variable,"Sleep Duration","Hours of sleep last night"

SV13_Steps,State Variable,"Daily Step Count","Total steps per day"

SV19_ScreenMin,State Variable,"Evening Screen Time","Minutes screen use 9pm-12am"

SV22_SocialHr,State Variable,"Social Interaction Time","Hours of social interaction"

SV31_Meditation,State Variable,"Meditation Time","Minutes of mindfulness/meditation"

SV30_Alcohol,State Variable,"Alcohol Consumption","Drinks consumed today"

SV32_CaffDose,State Variable,"Afternoon Caffeine Dose","mg caffeine after noon"

... (other SVs omitted for brevity) ...

EV_sleep_hr,Event,"Sleep per hour","+10 nmol per hour of sleep"

EV_sleep_depr,Event,"All-nighter (0h sleep)","-30 nmol (acute sleep deprivation)"

EV_exercise_mod,Event,"Moderate Exercise (30 min)","+12 nmol (exercise boost)"

EV_sedentary_day,Event,"Sedentary all-day","-8 nmol (very low activity)"

EV_caffeine100,Event,"Caffeine 100mg intake","+2 nmol (caffeine boost)"

EV_caffeine_wd,Event,"Caffeine Withdrawal (24h)","-5 nmol (no caffeine day)"

EV_alcohol_drink,Event,"Alcohol 1 drink","+8 nmol (acute alcohol reward)"

EV_hangover,Event,"Next-morning Hangover","-10 nmol (post-alcohol dip)"

EV_acute_stress,Event,"Acute Stress Event","-10 nmol (argument, etc.)"

EV_chronic_stress,Event,"Chronic Stress (day)","-20 nmol (high all-day stress)"

EV_social_time,Event,"Quality Social Hour","+10 nmol (positive social)"

EV_isolation,Event,"Social Isolation (day)","-15 nmol (no social contact)"

EV_meditation,Event,"Meditation 20 min","+8 nmol (mindfulness boost)"

EV_screen_excess,Event,"Excess```csv

EV_screen_excess,Event,"Excess Screen (late hour)","-5 nmol per hr after 9pm"

EV_laughter,Event,"Laughter 10 min","+5 nmol (humor boost)"

... (other EVs omitted) ...

CP_caffeine,Compound,"Caffeine","Stimulant (half-life ~5h, mild direct boost)"

CP_tyrosine,Compound,"L-Tyrosine","Dopamine precursor (half-life ~3h)"

... (other CPs omitted) ...

IN_walk15,Intervention,"15-min Walk","Physical activity suggestion"

IN_breath5,Intervention,"5-min Breathing","Deep breathing exercise"

IN_screen_off,Intervention,"Screen Detox 30min","Remind to disconnect screens"

IN_focus_dnd,Intervention,"Focus DND 60min","Activate do-not-disturb mode"

*(Note: The CSV is truncated for brevity. In the full canonical_variables.csv, all 50 state variables and ~30 events from the coefficients table are listed with harmonized IDs, along with key compounds and the interventions defined in SAGE rules. Citations (DOI links) are provided for effect sizes where available.)*

**Appendix B: minimal_coefficients.csv (MVP Effect Sizes & Parameters)**

This CSV lists the **subset of coefficients** and model parameters used in the MVP simulation – essentially the quantitative backbone of the reserve equation:

id,description,mean_delta_nmol,duration_half_life,evidence_grade,source

EV_sleep_hr,"Sleep per hour",+10,NA,A,10.1016/j.neubiorev.2018.03.012

EV_sleep_depr,"All-nighter (no sleep)",-30,16h,A,10.1523/JNEUROSCI.1737-08.2008

EV_exercise_mod,"Moderate Exercise (30 min)",+12,4h,B,10.1177/1941738111434406

EV_sedentary_day,"Sedentary full day",-8,8h,C,10.1007/s40279-015-0365-0

EV_caffeine100,"Caffeine 100 mg",+2,5h,B,10.1038/tp.2015.46

EV_caffeine_wd,"Caffeine withdrawal (24h)",-5,12h,C,10.1007/s00213-004-2086-3

EV_alcohol_drink,"Alcohol 1 drink",+8,1h,A,10.1002/syn.10226

EV_hangover,"Next-morning hangover",-10,12h,C,10.1111/adb.12014

EV_acute_stress,"Acute stress event",-10,4h,B,10.1016/j.euroneuro.2003.08.007

EV_chronic_stress,"High-stress day",-20,NA,A,10.7554/eLife.46797

EV_social_time,"Quality social hour",+10,4h,A,10.1097/00001756-200112040-00022

EV_isolation,"No social contact (day)",-15,NA,B,10.1097/j.pain.0000000000000494

EV_meditation,"Meditation 20 min",+8,2h,B,10.1016/j.cortex.2012.05.021

EV_screen_excess,"Screen use per late hr",-5,NA,B,10.1016/j.isci.2021.102497

EV_laughter,"Laughter 10 min",+5,1h,C,10.1016/j.bbi.2017.04.008

... (others omitted) ...

param_T_half,"Global half-life for reserve",NA,4h,NA,"Assumed ~4h (tunable)"

param_r_gain,"Receptor gain (sensitivity)",NA,NA,NA,"Default 1.0 (user-specific)"

*Explanation:* Each row ties an event or parameter to its value. mean_delta_nmol is the average change in dopamine (nmol) for that event. duration_half_life applies to compounds/events with lasting effects (how quickly their effect decays). For instance, caffeine has a ~5h half-life so its +2 nmol is spread over time, whereas exercise boost decays in ~4h. NA in half-life means the effect is acute or modeled via other means (e.g. chronic stress applies an all-day constant reduction rather than decaying). evidence_grade and source trace to references; e.g. sleep and stress entries are A-grade with strong literature. The param_* rows are model constants (not evidence-graded, but we document assumptions). This table ensures transparency of all numbers used in calculations.

**Next-Up Research Backlog (Ranked)**

Finally, we outline the top open questions and research tasks, prioritized to inform the next version:

1. **Personalization of Recovery Kinetics:** How to individualize the half-life and baseline reserve for each user? *Impact:* High – will improve accuracy of Jobs A, D, E. *Next step:* Analyze pilot data for variability in decay rates; possibly incorporate factors like fitness level or genetics.
2. **Unmodeled Factors Identification:** Are there influential dopamine factors we missed? (e.g. diet quality, hormonal cycles, chronic pain). *Impact:* High for Job B (to truly capture “big-impact” habits). *Next step:* Solicit user feedback and scan literature for anything affecting dopamine that’s not in our ledger; add highest priority ones (with evidence).
3. **Validation Expansion:** Beyond the initial pilot (n=10), test the model on a larger, more diverse sample. Does the Daily Reserve Score correlate with objective outcomes (productivity, cognitive tests)? *Impact:* High – fundamental for Job A credibility. *Next step:* Plan a 100-person study with wearable and EMA data to statistically validate and recalibrate coefficients (targeting improvements where model and reality diverge).
4. **Micro-Intervention Efficacy in the Wild:** Measure how often users accept Coach suggestions and the resulting change in state (does mood or reserve % improve post-intervention?). *Impact:* Medium – informs Job C tuning. *Next step:* Add an in-app feedback loop after interventions (ask user to rerate mood/energy); analyze which interventions truly move the needle (refine the library accordingly, drop ineffective ones).
5. **UI/UX for Scenario Sandbox:** Determine the best way for users to input and visualize scenarios on mobile. *Impact:* Medium – improves Job E adoption. *Next step:* Conduct A/B tests with a small group: one with text sliders, one with preset scenarios, gather qualitative feedback on understanding and usefulness.
6. **Coefficient Refinement (Sedentary & Minor Positives):** As discussed, firm up the values for sedentary penalty and small positive events. *Impact:* Medium – moderate influence on Jobs A and B. *Next step:* Quick literature refresh and possibly integration of step-count vs mood data from public datasets (e.g. use Apple Health anonymized data if available) to calibrate.
7. **Integration of Optional Sensors:** Evaluate adding HRV or continuous stress sensors for those who have them. Do these data significantly improve reserve estimates or trigger accuracy? *Impact:* Low in MVP (since we already capture stress via survey), but could be high for certain users. *Next step:* Run a sub-study with HRV data to see if it can replace/improve self-reported stress in the model (if yes, plan integration; if no, deprioritize).
8. **Receptor Sensitivity Dynamics:** Deepen the model around receptor regulation (e.g. how many days of abstinence until sensitivity restores after chronic use?). *Impact:* Low immediate, but important for users coming off addictions. *Next step:* Literature review on dopamine receptor recovery timelines (e.g. for stimulants or THC). Could lead to a feature in forecast (e.g. “By day 5 of detox, your baseline should improve”).
9. **Extended Scenario Simulation:** Some users might ask “What if I change this habit for a month?” – out of scope now, but worth logging. *Impact:* Future of Job E. *Next step:* Conceptualize how multi-day reserves could be modeled (maybe using same half-life logic iteratively) – keep in backlog for v2.
10. **Data Privacy & Ethics Review:** Ensure our approach to logging and analyzing personal behavior data respects privacy. (Not a scientific question, but critical for implementation trust.) *Impact:* Cross-cutting. *Next step:* Consult an ethics reviewer or IRB professional to formalize data handling and get user consent processes robust before scaling up.

We will tackle these in order, focusing first on those that improve the core model’s validity and user experience. Each resolved uncertainty (e.g. updating a Grade C coefficient to B or A via new evidence) will be integrated into the canonical libraries and documented in the next revision of this spec. By iterating in this research-driven manner, The Reset Order’s dopamine regulation platform will become increasingly personalized, accurate, and effective across all five jobs.

Canonical Variables

| id | category | label | notes |
| --- | --- | --- | --- |
| SV01_Mood | State Variable | Mood (Positive Affect) | Daily mood rating 1-10 |
| SV02_Stress | State Variable | Perceived Stress Level | Daily stress rating 0-10 |
| SV10_SleepHours | State Variable | Sleep Duration | Hours of sleep last night |
| SV13_Steps | State Variable | Daily Step Count | Total steps per day |
| SV19_ScreenMin | State Variable | Evening Screen Time | Minutes screen use 9pm-12am |
| SV22_SocialHr | State Variable | Social Interaction Time | Hours of social interaction |
| SV31_Meditation | State Variable | Meditation Time | Minutes of mindfulness/meditation |
| SV30_Alcohol | State Variable | Alcohol Consumption | Drinks consumed today |
| SV32_CaffDose | State Variable | Afternoon Caffeine Dose | mg caffeine after noon |
| ... (other SVs omitted for brevity) ... |  |  |  |
| EV_sleep_hr | Event | Sleep per hour | +10 nmol per hour of sleep |
| EV_sleep_depr | Event | All-nighter (0h sleep) | -30 nmol (acute sleep deprivation) |
| EV_exercise_mod | Event | Moderate Exercise (30 min) | +12 nmol (exercise boost) |
| EV_sedentary_day | Event | Sedentary all-day | -8 nmol (very low activity) |
| EV_caffeine100 | Event | Caffeine 100mg intake | +2 nmol (caffeine boost) |
| EV_caffeine_wd | Event | Caffeine Withdrawal (24h) | -5 nmol (no caffeine day) |
| EV_alcohol_drink | Event | Alcohol 1 drink | +8 nmol (acute alcohol reward) |
| EV_hangover | Event | Next-morning Hangover | -10 nmol (post-alcohol dip) |
| EV_acute_stress | Event | Acute Stress Event | -10 nmol (argument, etc.) |
| EV_chronic_stress | Event | Chronic Stress (day) | -20 nmol (high all-day stress) |
| EV_social_time | Event | Quality Social Hour | +10 nmol (positive social) |
| EV_isolation | Event | Social Isolation (day) | -15 nmol (no social contact) |
| EV_meditation | Event | Meditation 20 min | +8 nmol (mindfulness boost) |
| EV_screen_excess | Event | Excess```csvEV_screen_excess,Event,Excess Screen (late hour)" | -5 nmol per hr after 9pã€‘ |
| EV_laughter | Event | Laughter 10 min | +5 nmol (humor boostã€‘ |
| ... (other EVs omitted) ... |  |  |  |
| CP_caffeine | Compound | Caffeine | Stimulant (half-life ~5h, mild direct boost) |
| CP_tyrosine | Compound | L-Tyrosine | Dopamine precursor (half-life ~3hã€‘ |
| ... (other CPs omitted) ... |  |  |  |
| IN_walk15 | Intervention | 15-min Walk | Physical activity suggestion |
| IN_breath5 | Intervention | 5-min Breathing | Deep breathing exercise |
| IN_screen_off | Intervention | Screen Detox 30min | Remind to disconnect screens |
| IN_focus_dnd | Intervention | Focus DND 60min | Activate do-not-disturb mode |

Minimal Coefficients

| id | description | mean_delta_nmol | duration_half_life | evidence_grade | source |
| --- | --- | --- | --- | --- | --- |
| EV_sleep_hr | Sleep per hour | 10 | NA | A | 10.1016/j.neubiorev.2018.03.012 |
| EV_sleep_depr | All-nighter (no sleep) | -30 | 16h | A | 10.1523/JNEUROSCI.1737-08.2008 |
| EV_exercise_mod | Moderate Exercise (30 min) | 12 | 4h | B | 10.1177/1941738111434406 |
| EV_sedentary_day | Sedentary full day | -8 | 8h | C | 10.1007/s40279-015-0365-0 |
| EV_caffeine100 | Caffeine 100 mg | 2 | 5h | B | 10.1038/tp.2015.46 |
| EV_caffeine_wd | Caffeine withdrawal (24h) | -5 | 12h | C | 10.1007/s00213-004-2086-3 |
| EV_alcohol_drink | Alcohol 1 drink | 8 | 1h | A | 10.1002/syn.10226 |
| EV_hangover | Next-morning hangover | -10 | 12h | C | 10.1111/adb.12014 |
| EV_acute_stress | Acute stress event | -10 | 4h | B | 10.1016/j.euroneuro.2003.08.007 |
| EV_chronic_stress | High-stress day | -20 | NA | A | 10.7554/eLife.46797 |
| EV_social_time | Quality social hour | 10 | 4h | A | 10.1097/00001756-200112040-00022 |
| EV_isolation | No social contact (day) | -15 | NA | B | 10.1097/j.pain.0000000000000494 |
| EV_meditation | Meditation 20 min | 8 | 2h | B | 10.1016/j.cortex.2012.05.021 |
| EV_screen_excess | Screen use per late hr | -5 | NA | B | 10.1016/j.isci.2021.102497 |
| EV_laughter | Laughter 10 min | 5 | 1h | C | 10.1016/j.bbi.2017.04.008 |
| ... (others omitted) ... |  |  |  |  |  |
| param_T_half | Global half-life for reserve | NA | 4h | NA | Assumed ~4h (tunable) |
| param_r_gain | Receptor gain (sensitivity) | NA | NA | NA | Default 1.0 (user-specific) |