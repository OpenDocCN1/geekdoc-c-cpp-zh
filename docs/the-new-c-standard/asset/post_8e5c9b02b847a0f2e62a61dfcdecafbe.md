
also be external or internal. The terminals AND, THEN, and CAUSE represent various relationships that may connect states and events.

STORY -> SETTING AND EVENT_STRUCTURE
SETTING -> STATE= (AND EVENT*) | EVENT*
STATE* -> STATE ((AND STATE)*)
EVENT* -> EVENT (((AND | THEN | CAUSE) EVENT)*) ((AND STATE)*)
EVENT_STRUCTURE -> EPISODE ((THEN EPISODE)*)
EPISODE -> BEGINNING CAUSE DEVELOPMENT CAUSE ENDING
BEGINNING -> EVENT* | EPISODE
DEVELOPMENT -> EVENT* | SIMPLE_REACTION CAUSE ACTION | COMPLEX_REACTION CAUSE GOAL_PATH
SIMPLE_REACTION -> INTERNAL_EVENT ((CAUSE INTERNAL_EVENT)*)
ACTION -> EVENT
COMPLEX_REACTION -> SIMPLE_REACTION CAUSE GOAL
GOAL -> INTERNAL_STATE
GOAL_PATH -> INTENTION CAUSE OUTCOME | GOAL_PATH (CAUSE GOAL_PATH)
ATTEMPT -> EVENT*
OUTCOME -> EVENTS | EPISODE
ENDING -> EVENT* (AND EMPHASIS) | EMPHASIS | EPISODE
EMPHASIS -> STATE

The following is an example of a story following this grammar: [908]

- 1 It happened that a dog had got a piece of meat
- 2 and was carrying it home in his mouth.
- 3 Now on his way home he had to cross a plank lying across a stream.
- 4 As he crossed he looked down
- 5 and saw his own shadow reflected in the water beneath.
- 6 Thinking it was another dog and another piece of meat,
- 7 he made up his mind to have that also.
- 8 So he made a snap at the shadow,
- 9 but as he opened his mouth the piece of meat fell out,
- 10 dropped into the water,
- 11 and was never seen again.

Most attempts to find semantic narrative in software have been based on what are called programming plans. Global plans being built in a bottom-up fashion from a database of known local plans. A local plan is based on the control and data flow constructs of a group of statements (e.g., a loop over the elements of an array that performs some action when one of the elements matches a fixed value may match a linear search plan) (Hartman [556] discusses the recognition of local plans based on concepts from a number of domains, including application domain, mathematics, and known programming techniques; Wills [5904] describes building a database of clichés and searching for them in a graphical representation of the program).

The problem of recognizing a particular program plan in source code is NP-hard [1517] (O(S^A), where S is the size of the program, measured in units matched by subplans, and A is the number of subplans within the plan). Various matching heuristics have been proposed, including constraint-based methods Woods [1516].

Once detected plans (clichés, concepts, schemas, templates, or some other term) have been used to locate and correct common novice programmer mistakes [687], recognize algorithms that can be transformed into a more efficient form (e.g., matrix multiply) [588].

When presented with a sequence of actions people attempt to match them against patterns of action they are familiar with. A brief description, providing an overview, can have a significant impact on comprehension and recall performance (this issue is discussed elsewhere).

![](img/6ea6e31db55f4232776e312caa41a33e_1460_0.png)

Figure 1821.1: Parse, using the Story grammar, of the tale of a dog and piece of meat. Adapted from Mandler and Johnson, [908]

A person's experience with the form and structure of these repeated elements seems to be used to organize the longer-term memories they form about them. The following studies illustrate the effect that people's knowledge of the world can have on their memory for what they have read, particularly with the passage of time, and their performance in interpreting sequences of related facts they are presented with:

- A study by Bower, Black, and Turner [145] gave subjects a number of short stories describing various activities (i.e., scripts), such as visiting the dentist, attending a class lecture, going to a birthday party, etc., to read. Each story contained about 20 actions, such as looking at a dental poster, having teeth x-rayed, etc. There was then a 20 minute interval, after which they were asked to recall actions contained in the stories.

The results showed that subjects around a quarter of recalled actions might be part of the script, but that were not included in the written story. Approximately seven percent of recalled actions were not in the story and would not be thought to belong to the script.

A second experiment involved subjects reading a list of actions which, in the real world, would either be expected to occur in a known order or be not expected to have any order (e.g., the order of the floats in a parade). The results showed that, within ordered scripts, actions that occurred at their expected location were recalled 50% of the time while actions occurring at unexpected locations were recalled 18% of the time at that location. The recall rate for unordered scripts (i.e., the controls) was 30%.

- A study by Graesser, Woll, Kowalski, and Smith [521] read subjects stories representing scripted activities (e.g., eating at a restaurant). The stories contained actions that varied to the degree to which they were typical of the script (e.g., Jack sat down at the table. Jack confirmed his reservation, and Jack put a pen in his pocket).

![](img/6ea6e31db55f4232776e312caa41a33e_1461_0.png)

Figure 1821.2: Percentage of false-positive recognition errors for biographies having varying degrees of thematic relatedness to the famous person, in *after, before, famous*, and *fictitious* groups. Based on Dooling and Christiansen [372]

Table 1821.1: Probability of subjects recalling or recognizing typical or atypical actions present in stories read to them, at two time intervals (30 minutes and 1 week) after hearing them. Based on Graesser, Woll, Kowalski, and Smith [521]

| Memory Test | Typical (30 mins) | Atypical (30 mins) | Typical (1 week) | Atypical (1 week) |
|---|---|---|---|---|
| Recall (correct) | 0.34 | 0.32 | 0.21 | 0.04 |
| Recall (incorrect) | 0.17 | 0.00 | 0.15 | 0.00 |
| Recognition (correct) | 0.79 | 0.79 | 0.80 | 0.60 |
| Recognition (incorrect) | 0.59 | 0.11 | 0.69 | 0.26 |

The results showed (see Table 1821.1) that recall was not affected by typicality over short periods of time, but that after one week recall of atypical actions dropped significantly. Recognition (i.e., subjects were asked if a particular action occurred in the story) performed for typical vs. atypical actions was less affected by the passage of time.

- A study by Dooling and Christiansen [372] asked subjects to read a short biography containing 10 sentences. The only difference between the biographies read by subjects was that in some cases the name of the character was fictitious (i.e., a made up name), while in other cases it was the name of an applicable famous person. For instance, one biography described a ruthless dictator and used either the name Gerald Martin or Adolph Hitler.

After two days, and then after one week, subjects were given a list of 14 sentences (seven sentences that were included in the biography they had previously read and seven that were not included) and asked to specify which sentences they had previously read.

To measure the impact of subjects' knowledge about the famous person, on recognition performance, some subjects were given additional information. In both cases the additional information was given to the subjects who had read the biography containing the made up name (e.g., Gerald Martin). The *before* subjects were told just before reading the biography that it was actually a description of a famous person and given that person's name (e.g., Adolph Hitler). The *after* subjects were told just before performing the recognition test (they were given one minute to think about what they had been told) that the biography was actually a description of a famous person and given that person's name.

The results (see Figure 1821.2) are consistent with the idea that remembering is constructive. After a week subjects' memory for specific information in the passage is lost. Under these conditions recognition of sentences is guided by subjects' general knowledge. Variations in the time between reading the biography and identity of a famous character being revealed affected the extent to which subjects integrated this information.
