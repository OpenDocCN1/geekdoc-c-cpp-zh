# Binding → Theme → Protein
The binding involves p53.

FIGURE 8.4: Simple bio-event example.

# Protein → Cause → Positive regulation → Theme → Gene expression
LMP1 → upregulated → IL-10 → expression.

FIGURE 8.5: Sentence containing two events.

# Gene expression → Theme → Cause → Protein → Negative regulation → Theme → Positive regulation → Theme → Gene expression
Expression of IKK-alpha inhibited the upregulation of VCAM-1 Gene expression.

FIGURE 8.6: More complex sentence containing multiple events.

ontology) to denote the nature of the process described (e.g., positive regulation or binding). Figure 8.4 shows a simple example of a bio-event. The trigger (_binding_) allows the semantic event type Binding to be assigned. A single participant, _p53_, is identified as an entity of type PROTEIN and has been assigned the semantic role THEME, since it undergoes change as part of the event.

Figure 8.5 shows a more complex example, involving 2 events. Firstly, the protein _IL-10_ is identified as the THEME of the simple EXPRESSION event. The verb _upregulates_ is the trigger for the second, complex event, which has been assigned the semantic event type POSITIVE REGULATION. This event has two participants. The protein _LMP1_ has been identified as the CAUSE of the positive regulation event, while the THEME is the previously mentioned EXPRESSION event. Figure 8.6 shows a longer sentence, but demonstrates how event structures can encode complex semantics and normalize over different means of linguistic expression (e.g., the two different EXPRESSION events).

From the above examples, the central importance of analyzing textual structure to the automatic detection of events can be appreciated. Participants of events are typically structurally linked to the trigger verb or noun. For example, it is normally the case that the entity playing the role of AGENT in the event is the subject of the trigger verb, while the THEME is often the object. The detection of appropriate links between triggers and participants within complex biomedical descriptions is becoming increasing feasible, according to advances in the accuracy and robustness of language processing tools that have been adapted or tailored to biomedical text, such as deep syntactic parsers (e.g., Enju [188]).

To complete the event extraction process, structural analyses of the text must be mapped to appropriate semantic representations. Several types of mapping must be undertaken, e.g., to determine how different trigger words and phrases denote different event types, which may vary according to textual context. Additionally, correspondences must be determined between syntactic arguments of triggers and semantic participant types. Although some "typical" mappings between syntactic and semantic levels exist, such as those highlighted above, these are not universal, and they can vary, based both on the semantic type of the event and the idiosyncratic behavior of the specific verb or noun used to denote the event.

In order to address the issues of mapping from surface textual structure to semantic event representations, various resources have been created that provide direct evidence of how events manifest themselves in text. Event annotated corpora constitute collections of texts in which domain experts have manually identified and marked up events. They are used in training event extraction systems, usually through the application of machine learning techniques to the annotated data, and they can also act as a "gold standard" for evaluating the quality of events that are output by event extraction