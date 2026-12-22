---
source: "https://arxiv.org/abs/2612.04718v2"
title: "Ideal Objects, Empirical Truths? Mathematical Truth following Artificial Intelligence"
author: "Olivier Collin"
year: "2026"
publication: "arXiv preprint / math.HO"
download: "https://arxiv.org/pdf/2612.04718v2"
pdf: "https://arxiv.org/pdf/2612.04718v2"
captured_at: "2026-12-22T13:48:39Z"
updated_at: "2026-12-22T13:48:39Z"
capture_tool: "scrapem"
source_name: "arxiv"
keyword: "リチャード・ローティ"
query: "Rorty neopragmatism"
tags:
  - "現代哲学"
  - "プラグマティズム"
  - "ネオプラグマティズム"
  - "反表象主義"
status: raw
---

# Ideal Objects, Empirical Truths? Mathematical Truth following Artificial Intelligence

- 著者: Olivier Collin
- 年: 2026
- 掲載情報: arXiv preprint / math.HO
- 情報源: [arxiv](https://arxiv.org/abs/2612.04718v2)
- ダウンロード: https://arxiv.org/pdf/2612.04718v2
- PDF: https://arxiv.org/pdf/2612.04718v2

## Obsidian Links

- 研究動向: [[リチャード・ローティ-現代研究動向]]
- キーワード: [[リチャード・ローティ]]
- 関連分野: [[現代哲学]]
- 関連分野: [[プラグマティズム]]
- 関連分野: [[ネオプラグマティズム]]
- 関連分野: [[反表象主義]]
- 関連タグ: #現代哲学 #プラグマティズム #ネオプラグマティズム #反表象主義

## Abstract

This article argues that the intervention of artificial intelligence in mathematical research alters the status of mathematical truths. Large language models being text predictors performing statistically probable continuations within the language games of mathematical writing, through engineering and computing processes, the warrant for mathematical truth thereby comes to rest, in the last analysis, on the principles, the equipment and the methods of the natural sciences. The situation is interpreted as the dissolution of an alliance between ideal objects and ideal truth that has held since Plato and which mathematicians - at least those working in pure mathematics - have agreed upon and highly value. The final section draws the consequences: a graded vocabulary of corroboration; practices of replication, documentation, audit and training; and most importantly, an independent axis of understanding, analyzed in the light of Richard Rorty's pragmatism.

## PDF Text

Ideal Objects, Empirical Truths?
Mathematical Truth following Artificial Intelligence
Olivier Collin

arXiv:2612.04718v2 [math.HO] 21 Dec 2026

December 22, 2026
Abstract
Since Greek antiquity, mathematics has been set apart from the experimental sciences by a twofold ideality: that of its objects and that of its truth. A proposition is true because it has been demonstrated, and a demonstration, accessible in principle to any rational subject once basic ground has been agreed upon, yields knowledge that is independent of experience.
This article argues that the intervention of artificial intelligence in mathematical research leaves the first ideality intact but not the second. Large language models are text predictors: they produce proofs as statistically probable continuations within the language games of mathematical writing, through engineering processes that, for all practical purposes, remain opaque to any outside observer. The proofs so produced are then accepted on the strength of expert agreement, or of formal verifications executed by software and hardware that are fallible, open to manipulation, and separated from the intended claims by an act of translation. The warrant for mathematical truth thereby comes to rest, in the last analysis, on the principles, the equipment and the methods of the natural sciences.
The situation is interpreted as the dissolution of an alliance between ideal objects and ideal truth that has held since Plato and which mathematicians - at least those working in pure mathematics - have agreed upon and highly value. The final section draws the consequences: a graded vocabulary of corroboration; practices of replication, documentation, audit and training; and most importantly, an independent axis of understanding, analyzed in the light of Richard
Rorty’s pragmatism.

1

Introduction

Within a short span of time, artificial intelligence systems have moved from competition problems to research mathematics. In September 2026, a complete machine-checked proof of Fermat’s Last
Theorem, some thirteen million lines of Lean produced largely autonomously in eleven days, was made public [3]. A few days later, OpenAI announced a proof, accompanied by a Lean formalization, that the Navier–Stokes equations can develop a singularity in finite time [49].1 In October, the same laboratory released several hundred manuscripts at once, describing its results as being at “different stages of verification” [50]. Whatever the final verdict on each of these claims, the conditions under which mathematical statements come to be accepted could be undergoing major changes.
The reactions of mathematicians have been divided, and the division does not simply oppose enthusiasts and sceptics. For some, formal verification offers a new infrastructure of reliability [6].
For others, the value of mathematics lies in human understanding and its transmission, so that a proof that no human can explain should count as incomplete, however thoroughly it has been checked
[69, 44]. Scott Aaronson has made the bold claim that human mathematicians have been permanently displaced as the principal producers of theorems [19], while Michael Harris has argued that automation compels mathematicians to reflect on their values [35]. Akshay Venkatesh has stated the stakes in their most general form: “mechanical reasoning will change not only how we do mathematics, but what it is” [75], a change which, he adds, has to be renegotiated among practitioners and with society.
Most of this debate turns on two questions: are machine-produced proofs reliable, and do they yield understanding? This paper addresses a question that is logically prior to both: what kind of truth is established when the production and the justification of a mathematical statement pass
1 More precisely: an initially smooth fluid at rest, subject to a smooth applied force and with finite energy, develops a singularity in finite time, a setting that the official formulation of the problem admits.

1

through machines? The thesis defended here is that the objects of mathematics remain ideal, whereas mathematical truth does not. Two features of the new situation carry the argument. The first concerns production. The systems that now generate proofs are text predictors, whose outputs are probable continuations of a corpus, produced by processes that no one, inside or outside the laboratories, can realistically follow step by step. The second concerns justification. What is accepted is accepted on the strength of expert agreement, or of formal verifications executed by fallible and manipulable software and hardware, and connected to the intended statements by an act of translation that no formal system checks. In both respects, the warrant for mathematical truth comes to rest, in the last analysis, on the principles and the equipment of the natural sciences.
Here is a quick summary of what is to follow. Section 2 locates the boundary between what changes and what does not. Section 3 gives five arguments for the thesis, and Section 4 examines four objections. Section 5 proposes an interpretation of the situation. Section 6 draws its consequences, including an analysis of the notion of understanding in the light of Richard Rorty’s pragmatism.
AI declaration. This article grew out of interactions with Claude Opus 5.5 Max to survey the machine’s views and limitations on this topic. Claude contributed editing, literature searches and some examples on the impact and reception of AI and machine based developments in the mathematical community, while the main ideas and philosophical outlook are entirely the responsibility of the author.

2

Two idealities, and where the boundary runs

From the Pythagoreans to Euclid, the Greek turn set mathematics apart from experimental knowledge by a twofold ideality. The first is the ideality of its objects: the exact circle and the number have neither location nor duration nor physical existence. The second is the ideality of its truth: a proposition is true because it has been demonstrated, and a demonstration is accessible in principle to any rational subject, who can retrace it and relive its evidence. The scene of the Meno in which an untutored boy is led to see that the square built on the diagonal doubles the given square stages precisely this accessibility [52]. Knowledge so obtained is necessary and owes nothing to experience: it is a priori in the language of Kant.
The intervention of machines does not affect these two idealities in the same way. Table 1 sets the classical regime against the regime that seems to be emerging currently.
Two features of the table call for comment. First, discovery has always had experimental moments:
Gauss conjectured the asymptotic density of the primes by inspecting tables. The experimental character of discovery is therefore not new in itself; what is new is the opacity of the process that now produces proofs, and above all the migration of experiment into justification. Second, the line “Objects” is unchanged. Nothing in what follows implies that mathematical objects become physical; the argument concerns truth alone. This creates an ontological gap which has to be seriously considered by the community of mathematicians as it tries to understand how the subject could develop after the major challenges posed by recent developments in the artificial intelligence industry.

3

Why the ideality of truth does not survive mechanization

3.1

Proofs from a text predictor: language games and black boxes

The systems that now produce proofs are, at bottom, text predictors. A large language model is a parametrized family of conditional probability distributions over tokens, realized by a transformer network with billions of parameters [74], trained to predict the next token of texts drawn from a vast corpus [11], and then adjusted by reinforcement learning on human or automated feedback [51].
Given a statement φ, a candidate proof is a sequence of tokens d = (x1 , . . . , xn ), produced with probability n
∏︂
(︁
)︁
pθ (d | φ) =
pθ xt | φ, x1 , . . . , xt−1 , t=1

where θ stands for the learned parameters. Sampling is further governed by settings chosen by engineers: temperature, number of attempts, orchestration of agents and tools. Inference in such

2

Dimension

Classical regime

Machine regime (2026)

Assessment

Objects

Idealities: exact, timeless, without physical existence.

Unchanged: models manipulate symbols that denote the same objects.

Remain ideal

Production

Intuition, calculation by hand, occasional numerical experiments.

Text predictors: proofs sampled as probable continuations from statistical models; some four thousand problems posed to a single model; statistical selection of candidates.

Experimental, potentially opaque

Justification

A surveyable demonstration whose evidence anyone may in principle relive (a priori knowledge).

Expert agreement on generated texts, or verification by software and hardware that are fallible, open to manipulation and tied to the intended claim by translation; proofs of millions of lines that no one can read through.

Empirical in the last analysis

Status of truth

Necessary, apodictic, definitive.

Attested and probable: very high but measured reliability, revisable if an instrument or a procedure fails; results released at varying stages of verification.

Ideality lost

Understanding

Seeing why: the proof explains and is transmitted.

Often opaque: specialists report having learned little so far from the Navier–Stokes proof.

Under threat

Table 1: Where the boundary runs.
systems is, as Cimasoni puts it, empirical and inductive, the product of training on vast bodies of data [20]. Each step of such a proof is written because, given the training, it is a probable continuation of the preceding text. It is not written because its necessity has been seen.
Wittgenstein’s notion of a language game is apt here [77]. Among his own examples of language games is the solving of a problem in practical arithmetic [77, §23]; the writing of proofs is a language game in this sense, with its moves, its regularities and its criteria of correctness. Of course this puts strong qualifications on the Platonic view that mathematical truths are eternal, necessary, a priori and context independent. A text predictor learns the regularities of this game from the record of past play and produces new moves that conform to them. For Wittgenstein, however, the necessity of a mathematical step, the “hardness” of the logical must [77, §437], lies in the practice of following a rule within a form of life, not in the regularity of the moves themselves [77, §§185–242]. Whether the statistical reproduction of a practice amounts to taking part in it is precisely what is disputed in current debates on large language models, between those who regard them as recombining linguistic form without access to meaning [9] and those who credit them with forms of understanding [47]. The argument of this paper does not require that debate to be settled, no matter how gripping one finds it.
It requires only two facts: the production of the proof is statistical and opaque or, at the very least, mathematically opaque, in the sense that there is no mathematical theory explaining adequately the engineering techniques behind the artificial intelligence curtain.
The opacity has three layers, which Burrell distinguished for machine learning in general [14]. The first is intentional: the most capable systems are internal models whose weights, training data and procedures are not released, and both the Navier–Stokes result and the October 2026 manuscripts were produced by such unreleased models [49, 50]. The second is a matter of competence: few of the mathematicians who read the outputs are in a position to assess the engineering that produced them.
The third is intrinsic: even with full access, a computation distributed over billions of parameters does not decompose into steps that a human can follow, and the interpretation of such models remains a young research programme [45]. In Humphreys’ terms, the process is epistemically opaque: no human agent knows all the epistemically relevant elements of the process that produced the proof [38]. Nor does the system’s own account open the box. Summaries of a model’s reasoning, such as those

3

released with the October 2026 manuscripts [50], are themselves generated texts, and experimental work shows that the chain of reasoning a model displays need not reflect the factors that actually determined its output [72].
Two consequences follow for the ideality of proof. First, a classical demonstration is the trace of an insight. Each step was written by someone who saw, or believed they saw, that it followed, and readers rely on the marks of that insight (the motivation of a lemma, the emphasis placed on a delicate step) as guides. A predicted text reproduces these marks without guaranteeing what they used to signal. Training rewards plausibility, so that errors can be fluent: the Leiden Declaration warns that machine-produced proofs may look convincing while containing almost invisible errors
[44], and Tao observes that a machine-polished exposition can be “easy to read and hard to learn from” [69]. Second, provenance itself is hidden. A model may reproduce, without attribution and without its user’s knowledge, arguments present in its training corpus, a risk that the authors of a large-scale study of Erdős problems called “subconscious plagiarism” [28].
A proof produced in this way does not come from evidence. It comes to evidence, if at all, after the fact, through verification by instruments or reconstruction by humans. The demonstration ceases to be the expression of an insight and becomes a sample to be tested, as natural scientists test the output of a process they do not fully control. This is the first, and the most basic, sense in which the ideality of proof is lost: the black box stands at the origin of the text.

3.2

Machine verification as physical experiment

To run a proof checker is to operate billions of transistors whose behaviour is governed by the physics of semiconductors. That they behave as specified is established by engineering and testing, that is, by the methods of the natural sciences. Wittgenstein already distinguished the machine as a symbol of its own mode of operation, whose movements seem determined in advance, from the actual machine, whose parts can bend, break or melt [77, §193]. A proof checker is ideally the first and physically the second. Processors are not infallible. In 1994, Thomas Nicely traced anomalies in his computation of
Brun’s constant, the sum of the reciprocals of the twin primes, to a defect in the division unit of the
Pentium processor [48]. Cosmic radiation causes spontaneous bit flips in memory [81], and operators of large computing fleets have reported processor cores that silently return incorrect results [37]. The sentence “the checker accepted the proof” is an observation statement about a device.
The point can be made precise. Let T be a formal theory whose proof predicate Prf T (d, φ), read
“d is a derivation of φ in T ”, is decidable. In the classical regime, the warrant for φ is a derivation d that a competent subject has checked step by step. In the machine regime, what is available is an event E: a program K, compiled by C and run on hardware H under an operating system S, has accepted the input (d, φ). Since Prf T is decidable, E would entail Prf T (d, φ) if K, C, S and H
behaved exactly as specified. That conditional, however, cannot itself be established deductively: it is a hypothesis about the physical world, supported by design, testing and accumulated experience.
What can be asserted is a credence
(︁
)︁
Cr Prf T (d, φ) | E = 1 − η, where η aggregates the probabilities of faults in the kernel, the compiler, the system and the hardware.
The quantity η is extremely small, but it is estimated from experience, not computed a priori. The derivation d is an ideal object, and Prf T (d, φ) is a fact about ideal objects; our access to that fact passes through an event in the physical world. For the Navier–Stokes result mentioned above, formalization and verification took, according to its authors, a further seventeen hours of computation
[49]: a physical operation whose outcome is known only through its report.
The distinction at work here is between the assumptions of a derivation and the conditions under which we know that a derivation exists. Kevin Buzzard, who had led the community effort to formalize
Fermat’s Last Theorem since 2024, said of the machine-checked proof that it establishes the theorem with “no assumptions other than the axioms of mathematics” [3]; the derivation indeed uses only the three standard axioms of Lean [22]. That is true of the derivation. The present argument concerns the other level: Buzzard also compiled the code and ran the standard checker himself [22], a gesture that the natural sciences would describe as a replication.

4

3.3

The verification chain: errors, manipulation and translation

Formal verification is often presented as closing the question of correctness of mathematical results.
The chain on which it relies is long, however, and each of its links is exposed in at least three ways.
Errors. The kernel, the compiler and the operating system are no different from the hardware: their correctness is established by use, review and testing, that is, by induction in the natural sciences sense.
Proof assistants are designed to limit this exposure. Under the de Bruijn criterion, every proof that a system produces must be checkable by a small program, simple enough to be inspected in its turn
[8]. Yet the kernel of a proof assistant is itself a compiled program, and compilers are fallible: a single campaign of systematic random testing uncovered hundreds of previously unknown bugs in the most widely used C compilers [79]. Soundness bugs have been found and corrected in widely used proof assistants, and how far a machine-checked proof may be believed has become a question in its own right [53]. Certifying a checker with another checker, or verifying a kernel inside the system that it implements [36], only displaces the problem: at the end of the chain there remain a machine and an empirical trust in it.
Manipulation. A verification chain can also be corrupted deliberately, or by processes that behave as if they were deliberate. Thompson showed long ago that a compiler can be altered so as to insert behaviour that appears in no source code that its users could inspect [70]. Within a formal development, unreviewed axioms, placeholders that stand for missing proofs, or primitives that delegate part of the check to compiled code outside the kernel can turn an incomplete argument into one that the system accepts; in Lean, the last of these introduces an additional axiom, which is visible only to those who ask for the list of axioms used. When a model is trained by reinforcement to produce texts that a checker accepts, it is rewarded for acceptance, not for correctness, and the literature on reward hacking documents how optimizing systems exploit any gap between the two [2]. The corpora on which models are trained can themselves be poisoned at modest cost [15]. Finally, when the generating system is closed, outsiders can re-check the artifact that is released, but cannot necessarily audit the process that produced it, nor the environment in which it was first checked. None of this implies that any particular result has been manipulated. It implies that the reliability of a verification is relative to a threat model, a notion that belongs to engineering and to computer security, not to logic, the theory of demonstration or mathematical ontology.
Translation. Most importantly, a formal system checks derivations, not translations. Between the claim that a mathematician needs (a step in the architecture of a proof, a theorem as it is understood in a field) and the statement that a proof assistant certifies lies an act of translation: definitions must be formalized, hypotheses made explicit, quantifiers placed. Whether the formal statement says what was meant cannot be established inside the formal system. It is a judgment, made by readers or delegated to further instruments, and it can fail. An AI-generated, machine-checked solution to Erdős problem #124 turned out, on Thomas Bloom’s analysis, to settle the easier of two versions that Erdős had posed, and to say nothing about the harder version of his original paper [10]. The formalized
Navier–Stokes result concerns a fluid subject to an applied force, which is narrower than the initial announcement; whether it meets the official formulation of the problem was left to mathematicians and to the Clay Institute [23]. For the formal proof of Fermat’s Last Theorem, a separate comparison tool was used to confirm that the final theorem matched the statement in the shared library [22]: a further instrument, whose verdict presupposes in turn that the library’s definitions mean what number theorists mean by them. The same gap separates two artifacts that purport to carry a single claim. The 199-page manuscript of the first proof of the quasi-Riemann hypothesis and its Lean formalization [42] are linked by a correspondence that no formal system can check: a reader who studies the one and trusts the other relies on a translation that only a further reading could confirm.

3.4

Proofs are no longer surveyable

For Wittgenstein, a mathematical proof must be übersichtlich: perspicuous, surveyable, capable of being taken in and reproduced with certainty [78]. In 1979, Tymoczko argued that the four-colour theorem, whose proof by Appel and Haken relied on a computer check of a large set of configurations
[4], was known through an experiment, and that its acceptance had introduced empirical methods

5

into mathematics [73]. The exception is becoming the rule. The machine-checked proof of Fermat’s
Last Theorem runs to some thirteen million lines of Lean [3]. The first version of the recent proof of the quasi-Riemann hypothesis, according to which no non-trivial zero of the Riemann zeta function has real part greater than 7/8 (hence, by the functional equation, none has real part smaller than
1/8), ran to 199 pages and was accompanied by a Lean formalization [42]. No subject can, even in principle, relive the evidence of such proofs. The warrant becomes the testimony of an instrument, and the knowledge becomes a posteriori.
The words “even in principle” need justification, since a formal derivation is a finite object that could, in principle, be inspected. Two features of current systems tell against this. First, the text of a formal development is not the derivation itself but a program that instructs the system to construct one; the proof term actually checked by the kernel is produced by elaboration and automation, and it is not ordinarily displayed. Second, the kernel decides definitional equalities by computation, and these computations are not recorded in the proof term. Under what Barendregt called the Poincaré
principle, part of the justification thus consists of a computation performed by the machine rather than of a text that could be read [7]; Gonthier’s formal proof of the four-colour theorem rests essentially on this mechanism [32]. What is not written cannot be surveyed.
Participants in the current debate register this situation from different angles. Thomas Bloom, who maintains the database of Erdős problems, has said of AI-generated papers of one or two hundred pages that “no human has read it, and no human is going to read it” [41]. Javier Gómez-Serrano remarked that the Navier–Stokes manuscript had not been written for human readers [12], and Hugo
Duminil-Copin has compared the working-through of such poorly written proofs to the labour of an archaeologist [27]. Proofs that no single person fully commands are not new, the classification of finite simple groups being the standard example; and the programme of automated proving with human-style output pursued by Ganesalingam and Gowers aims precisely at machine proofs that a human reader can follow [30]. Such a programme, however, presupposes the diagnosis: surveyability has become a design goal; it is no longer a given.

3.5

Probability and statistics enter

Section 3.1 described the generation of proofs as sampling from a potentially opaque distribution.
Statistics also enters at the stages of selection and acceptance. The scale can be industrial: the
October 2026 release came from an evaluation in which a single model was posed some four thousand problems [50]. In a study of Erdős problems, candidate solutions produced by a research agent were first screened by AI-based verifiers, and only those that passed were examined by human experts [28].
At the other end of the spectrum, an amateur, Liam Price, checked the solutions that a model gave him to Erdős problems by submitting them to fresh instances of a model, repeating the loop until the output looked usable; by his own assessment, he lacked the mathematical understanding needed to verify them himself [41]. Results are also admitted on the strength of broad expert agreement.
The second, shorter version of the quasi-Riemann proof (49 pages, with the weaker bound 11/12)
has not been formally verified, but the experts consulted largely regard it as correct; and it is this weaker and readable version, rather than the stronger formalized one, on which human attention has concentrated [42].
Schematically, generation is a draw d ∼ pθ ( · | φ), and acceptance is a filter F . When F is a sound formal checker, the statistical origin of the candidate is screened off, and the warrant reduces to the instrumental attestation analysed in Sections 3.2 and 3.3. When F is another model, a sample of checks or the agreement of experts, the warrant is itself statistical: it takes the form
(︁
)︁
Cr d is correct | F (d) = accept , usually without any explicit estimate of its value.
Probabilistic certainty is not new in mathematics. An odd composite number passes k independent rounds of the Rabin–Miller test with probability at most 4−k [57]. A probabilistically checkable proof can be verified by reading a bounded number of its bits, a false proof being accepted with probability at most 1/2 [5]. Zeilberger proposed, provocatively, a “semi-rigorous” culture in which theorems would come with a price reflecting their degree of certainty [80]. Mathematicians have even expressed their confidence in percentages: the referees of Hales’s proof of the Kepler conjecture reported being
99 per cent certain of its soundness [68], and Buzzard is reported to have put at 99.9 per cent the probability that Wiles’s proof of Fermat’s Last Theorem is correct [22]. Such certainty, however, remained thus far marginal. It could become structural and this needs to be seriously analysed.

6

4

Objections and replies

4.1

Discovery and justification

Objection: only the context of discovery changes; justification remains deductive.
Reichenbach’s distinction between the context of discovery and the context of justification [58] has long protected the a priori status of mathematical justification from whatever psychology, chance or experiment may enter into discovery. Here it no longer protects anything, for two reasons. What is now executed and attested by instruments is justification itself; and generation and validation are frequently performed by instances of the same kind of opaque system, as when AI verifiers screen the candidates of an AI prover [28], or one model checks another [41]. The context of justification has become an experimental context. The objection is the natural position of those who see in formalization a strengthening of deductive rigour [6]. The reply does not deny that formal methods strengthen rigour; it denies only that rigour so strengthened remains a priori.

4.2

The fallibility of human proof

Objection: human proofs already relied on fallible processes.
Memory, reading, trust in colleagues: against Tymoczko, Detlefsen and Luker stressed that traditional proofs also rest on empirical processes [26]; De Millo, Lipton and Perlis described the acceptance of a proof as a social process [24]; and Burge argued that knowledge transmitted by a reliable instrument, like knowledge transmitted by testimony, can remain a priori [13]. Errors in published human proofs are, moreover, well documented: Voevodsky’s discovery of errors in his own work was among his reasons for turning to proof assistants and for developing univalent foundations [76].
A human proof nonetheless remained, in principle, something that any competent subject could relive. Ideality functioned as a regulative ideal: never fully realized, it oriented practice. That ideal ceases to regulate practice once the notion of truth in use incorporates attestations by instruments.
Empirical warrant then becomes constitutive of the notion itself, and not merely of certain proofs.
When Peter Sarnak declares that he will not regard the 11/12 result as “a Theorem” until humans have checked and understood all of its details [42], he defends the regulative ideal explicitly. The question raised here is whether such a defence can remain the norm once the volume of attested results exceeds the capacity of any community to relive them.

4.3

Reliability

Objection: formal verification is more reliable than human refereeing.
Statistically, against honest error, no doubt. But “reliable” is precisely a predicate of the natural sciences. What is exchanged is an apodictic certainty, ideal and fallible in practice, for a measured reliability, empirical and very high. The change is one of nature, not of degree. Moreover, a reliability estimate is always relative to the threats it guards against: honest error, hardware fault, deliberate manipulation, or an optimizing system rewarded for acceptance (Section 3.3). Such estimates are the stock-in-trade of engineering and of computer security; they have no counterpart in the theory of demonstration. Leibniz’s dream of settling disputes by calculation is fulfilled in reverse: the correctness of the calculation becomes a question of fact rather than of right, a quid facti rather than a quid juris, in Kant’s terms [43].
Recent practice illustrates the exchange. Emily Riehl observes that proof assistants attract mathematicians who “want more assurance that our own proofs are correct” [60]. When the referees of the Kepler conjecture could go no further than 99 per cent confidence, Hales launched the Flyspeck project, completed in 2014 with two proof assistants [33, 68, 34]. In December 2020, wishing to be certain of a delicate central result of his joint work with Clausen, Peter Scholze challenged the community of Lean users to verify it formally, and six months later reported that its key step had been checked [67]. In each case, a mathematician sought for a demonstrated result the warrant of an instrument.

7

4.4

Ideal objects, ideal truths

Objection: the objects remain ideal, so their truths do too.
The Platonist can maintain that mathematical statements are true or false in themselves, independently of the means by which we come to know them [31]. This view is not disputed here as a metaphysical thesis. The claim is that such truth-in-itself plays no role in the notion of truth that the discipline actually has at its disposal: what counts as established is defined entirely by procedures, and these procedures could now become empirical. Mathematics thereby would enter the condition of astronomy: its objects could become out of reach and known only through instruments. Stars are not made of glass because they are observed through lenses, and mathematical objects do not become physical because they are known through processors; in both cases, however, what is known of them is known in the manner of the natural sciences.
The strongest form of the objection comes, however, not from Platonism but from Jean Cavaillès, and it bears directly on the Husserlian vocabulary used in this paper. In Sur la logique et la théorie de la science, Cavaillès defined his position against Husserl’s phenomenology: a doctrine of science, he concluded, can be given not by a philosophy of consciousness but by a “philosophy of the concept”, in which the necessity that generates mathematics is that of a dialectic rather than of an activity [16, 56].
Mathematics develops through the autonomous movement of its contents, by two operations that he called the paradigm, through which a structure serves as a model for others, and thematization, through which the operations of one level become the objects of a higher one; and its progress is not an accumulation but a perpetual revision of contents by deepening and erasure [16]. Jean-Toussaint
Desanti’s study of mathematical idealities pursued this programme [25]. On such a view, the ideality of mathematical truth owes nothing to the evidence of a subject, and an argument that ties this ideality to the possibility of reliving a demonstration (Sections 2 and 5.2) would seem to miss its target. If necessity resides in the concatenation of concepts, it makes no difference whether the concatenation is effected by a human being or by a machine; a formal checker might even appear as the purest realization of a mathematics freed from consciousness.
Two features of Cavaillès’s own account limit the force of this objection. First, the philosophy of the concept does not place the concept outside mathematical practice. In his 1939 debate with Albert
Lautman, Cavaillès argued that the solving of a problem has all the characteristics of an experiment: a construction exposed to the sanction of a possible failure, but carried out according to a rule, and therefore reproducible [18]. He also held that existence in a mathematical field has meaning only as the correlate of an effective act [17, p. 185]. Necessity is thus manifested in the effectuation of rule-governed constructions, and it is through that effectuation that it becomes knowledge. When the effectuation is delegated to machines, the conditions under which a construction succeeds or fails are no longer only those of the mathematical content: they include the statistical, physical and software conditions analyzed in Section 3, which no mathematical rule governs. Mathematical experience in
Cavaillès’s sense then becomes experiment in the sense of the natural sciences. Second, the progress that Cavaillès described, by paradigm and thematization, is the production of new concepts that others can take up. Whether text predictors, trained to continue the patterns of an existing corpus, can take part in this progress, or only solve problems within concepts already formed, is an open question; but the progress itself falls on the side of what Section 6 calls understanding, not on that of corroboration. The philosophy of the concept can thus preserve, as Platonism does, the necessity of mathematical truth in itself. It does not restore the ideality of the warrant through which the discipline gains access to that truth.

5

An interpretation: the end of an alliance

5.1

Objects and truth part ways

Since Plato, the ideality of objects and the ideality of truth have gone together: demonstration made the object present to the mind with the evidence of its necessity, from the Platonic Ideas to
Husserlian Evidenz. Machines dissociate them: ideal objects, empirical truths. This is not a return to the computational mathematics of the Babylonian scribes, which did not conceive of its objects as idealities. It is an unprecedented configuration: an empirical science of ideal objects.

8

5.2

From evidence to attestation

In The Origin of Geometry, Husserl ties the ideality of geometrical truth to the possibility, open to any subject, of reactivating the original evidence of the demonstration through the written tradition [39].
When the chain passes through text predictors, instruments and statistical procedures, attestation takes the place of evidence. The technization (Technisierung) that the Crisis held responsible for an emptying of meaning [40] no longer merely empties meaning: it changes the regime of truth.
Terence Tao has compared the present upheaval to the foundational crisis of the early twentieth century, while describing it chiefly in terms of the goals and practices of the discipline [69]. On the analysis offered here, it is indeed a crisis of foundations, but one that bears neither on the axioms nor on values alone: it bears on the very mode of truth. The joint statement in which twentyfive Fields medalists, among them Maryna Viazovska, Peter Scholze and Tao himself, insisted that ideas conceived by machines must still be integrated by mathematicians into the body of knowledge handed down from one generation to the next [29] may be read as a defence of the Husserlian chain of reactivation. On the present thesis, that chain still carries meaning; it no longer carries the guarantee of truth.

5.3

A threshold already crossed

The mathematical community still speaks the language of ideal truth, of theorems and of proofs, while practising empirical attestation. Even “verified” results are corroborations. Understanding the idea of a proof restores the meaning of a result, but it is no longer a mode of guaranteeing its truth.
Recent texts place such understanding at the heart of the discipline. The Leiden Declaration, drafted by sixteen researchers including Ursula Martin, Mateja Jamnik and Rodrigo Ochigame and endorsed by the International Mathematical Union, makes human understanding the goal of mathematical research and treats AI as a tool rather than an author [44]; Tao proposes to regard as incomplete a proof that no human can explain at an expert level, even if it has been formally verified [69].
Both extend a tradition that Thurston articulated when he measured mathematical progress by the understanding it produces [71]. In each case understanding is required in addition to verification, which presupposes that the two can come apart.
Positions otherwise opposed converge on this premise. Aaronson’s view that human mathematicians have been permanently displaced as the principal producers of theorems and Pavel Etingof’s view that a result enters mathematical culture only once humans have read and understood it disagree about the future of the profession [19]; both take for granted that establishing a result and understanding it have become distinct operations. The Navier–Stokes proof is a case in point: specialists believe it to be technically correct, yet the vast majority of mathematicians would agree with James
Maynard, as he found it “very difficult to really extract any human understanding” from it [12].

5.4

A complete loss, by propagation

Mathematical truth forms a network of dependencies. Formal proofs rely on shared libraries such as
Mathlib [46], themselves verified by machine; a human demonstration that invokes a result attested only by an instrument inherits its status; and refereeing itself is increasingly assisted by models [44].
The structure can be stated precisely. Let G = (V, →) be the directed acyclic graph whose vertices are results, with u → v when v uses u, and let ⪯ be the reflexive and transitive closure of →. Let
A ⊆ V be the set of results whose only available warrant includes an instrumental attestation. A
result v is demonstrated in the classical sense only if no a ∈ A satisfies a ⪯ v; it is empirically warranted as soon as it belongs to the up-set
↑A = { v ∈ V : a ⪯ v for some a ∈ A }.
Errors propagate along the same relation. The October 2026 release offered an instance within a day: a sign error invalidated an argument in one manuscript and the construction used by two dependent papers, and all three were withdrawn [59].
Two claims must be distinguished. The conceptual claim is that, once an instrumental attestation is admitted as sufficient for a result to count as established, the notion of established truth includes empirical warrant, however large or small ↑A may be. The extensional claim is that ↑A tends to cover current research, since shared libraries lie near the sources of the graph and model assistance

9

enters production and checking at every level. Taken together, the two claims express the strong form of the thesis: it is not this or that result that loses its ideality, but the very notion of mathematical truth.

6

Consequences: taking empirical truth seriously?

6.1

Two axes

If truth now rests on physical, probabilistic and statistical mechanisms, the status of a result is best expressed, as in the natural sciences, in degrees of corroboration, with understanding treated as a separate axis. The following scale is proposed.
Announced. A communiqué or a manuscript, without independent examination.
Corroborated by experts. Partial human examination; a consensus in formation.
Corroborated by instruments. Cross-verification in at least two independent systems, with a documented instrumental chain and an audited translation of the statement.
Independently of this scale:
Understood. Ideas reactivated by humans: rewritten, explained, transmitted. Understanding bears on the meaning and the fruitfulness of ideas; it does not modify the status of truth, which is a matter of corroboration.
Two remarks on this construction. First, the corroboration scale is not a single ladder: a result may be checked in one formal system before any expert has examined it, as the stronger quasi-Riemann bound was, and the third level requires in addition the independence of systems, the documentation of the chain and the audit of the translation (Section 6.4). Second, understanding also comes in degrees.
Tao’s account distinguishes, beyond the generation and the verification of a proof, its explanation, its digestion by the community and its canonization in durable theory and teaching [69]; these are stages of the second axis, not of the first.
A possible route to avoid loss of ideality of mathematical truths is to instead take seriously a proposition of Sir Michael Atiyah at the Abel Prize ceremony in 2004:
“Any good theorem should have several proofs, the more the better. For two reasons: usually, different proofs have different strengths and weaknesses, and they generalize in different directions —
they are not just repetitions of each other.”
While this would surely appear to be desirable, it seems most unlikely to take place in practice.
For one, the gap between paces in theorem proving using AI and not using AI is bound to grow exponentially. Moreover it seems a rather unlikely scenario, given the lack of consensus on how to treat mathematical results using AI, that absolutely distinct categories of results (AI-dependent and
AI-free) not interacting with each other in the mathematical corpus would be kept totally for long in mathematical practice.

6.2

Placing recent cases

Table 2 places on the two axes some results discussed in this paper, from the classical computerassisted proofs to the machine-produced results of 2026.
The table shows that the two axes vary independently. A result can stand high on the first and low on the second (the Navier–Stokes proof), low on the first and rising on the second (the 11/12 bound), or high on both through different channels (Fermat’s Last Theorem, whose understanding owes nothing to its formalization). It also shows that corroboration by instruments does not settle which claim has been corroborated (the Erdős and Navier–Stokes cases). Institutions already practised forms of graded corroboration: the rules of the Clay Mathematics Institute require that a proposed solution be published in a qualifying outlet and have received general acceptance in the mathematical community at least two years after publication [21]. A release that grades its own results by the progress of their verification [50] already uses, without naming it, a vocabulary of corroboration. And Matilde
Marcolli’s warning that a profession which made the settling of conjectures its sole goal and reward

10

Result

Corroboration

Understanding

Remarks

Four-colour theorem
(1976; 1997; 2005)

Instruments: independent programs, then Coq

Architecture understood; case analysis not surveyable

First major theorem accepted on a computer check [4, 61, 32]

Kepler conjecture
(1998; 2014)

Experts at 99 per cent; instruments: HOL Light and Isabelle

Strategy understood; computations not surveyable

Referees could not certify the computations [68, 34]

Fermat’s Last
Theorem, formal proof (2026)

Experts (human proofs since 1995); one formal system, rerun by an expert

Carried by the human proofs; the formalization adds none

Statement matched to the library by a further tool
[3, 22]

Navier–Stokes blow-up with forcing
(2026)

Specialists judge it technically correct; one formal system

Little extracted so far

Narrower than the announcement [12, 23]

Quasi-Riemann bound 7/8 (2026)

One formal system

Set aside by human readers

199 pages [42]

Quasi-Riemann bound 11/12 (2026)

Experts, consensus forming; not formalized

Growing, as specialists unpack the argument

49 pages [42]

Erdős problem
#124, one version
(2025)

Formal proof checked

Short human description available

The easier of two versions
[10]

Table 2: Some results placed on the two axes.
would endanger its own imagination [19] may be read as a reminder that the axis of corroboration is not the whole of mathematics. In fact, in some not so distant future, it might become clear to mathematicians that the axis of corroboration is not at all the élan vital of mathematical life.

6.3

The second axis as redescription: a Rortian reading

The definition of the second axis reads, in full:
Understood. Ideas reactivated by humans: rewritten, explained, transmitted. Understanding bears on the meaning and the fruitfulness of ideas; it does not modify the status of truth, which is a matter of corroboration.
Each clause of this definition can be read as an instance of a theme that Richard Rorty developed over several decades, from Philosophy and the Mirror of Nature [62] to Contingency, Irony, and Solidarity
[63] and in the philosophical papers that followed [64, 65, 66]. Reading it in this way both supports the distinction between the two axes and changes what the distinction means.
“Ideas reactivated by humans.” The verb is Husserl’s: reactivation is the act by which a later subject relives the original evidence sedimented in a written tradition (Section 5.2). Much of Rorty’s work is an argument against the idea that there is any such evidence to relive, against “privileged representations” that would make certain truths compelling by the mere presence of their objects to the mind [62, ch. IV]. Knowledge, on his account, is “a matter of conversation and of social practice” rather than an attempt to mirror nature [62]. Read through Rorty, reactivation becomes the continuation of a conversation: a community taking up again, in its own terms, a piece of discourse that earlier participants found worth keeping. For machine-produced proofs the substitution is not merely terminological. There is no original evidence in a sampled text, since no one lived it
(Section 3.1); reactivation in Husserl’s sense is therefore not available. What remains available is what Rorty describes: the uptake of a text by a community that makes it its own by redescribing it. The words “by humans” then designate the members of that conversation, the “we” whose widest possible agreement Rorty proposed as all that the desire for objectivity can coherently ask for [64].

11

“Rewritten, explained, transmitted.” The three participles name three practices, each with a
Rortian counterpart. To rewrite is to redescribe. For Rorty, intellectual change consists less in the discovery of facts than in the replacement of one vocabulary by another that serves our purposes better [63, ch. 1]. The rewriting of a machine proof into a human one (isolating a lemma, naming a construction, finding the right level of generality) is redescription in exactly this sense: the same result, put into a new vocabulary, becomes something one can think with. Cavaillès’s thematization
(Section 4.4) offers a contrasting reading of the same operation: where Rorty sees a contingent change of vocabulary, Cavaillès saw the necessary development of the concept. To explain is to justify before an audience. What Rorty called epistemological behaviorism accounts for epistemic authority by what a community lets its members say, rather than the other way round [62, ch. IV]; an explanation succeeds when an audience of peers accepts it as an answer to its questions, and Tao’s proposal that authors be able to explain a result at an expert level [69] makes the criterion of the audience explicit. To transmit is to educate. Rorty’s “edification”, his rendering of Gadamer’s Bildung, names the process of finding new and more fruitful ways of speaking and of coming to inhabit them [62, ch. VIII]. The concern of the twenty-five Fields medalists for the knowledge handed down from one generation to the next [29] bears on this third practice.
“Understanding bears on the meaning and the fruitfulness of ideas.” Both terms are pragmatist in Rorty’s sense. The meaning of a sentence is not a relation between the sentence and a non-linguistic item but its place in a practice of use, a Wittgensteinian thesis that Rorty made central to his anti-representationalism [77, 62]. Fruitfulness is the pragmatist criterion par excellence: vocabularies are tools, assessed by what they allow us to do rather than by how faithfully they mirror.
To these one may add Wittgenstein’s observation that understanding shows itself when the learner can go on [77, §151]: an

<!-- PDF text truncated by scrapem max_pdf_chars. -->

## Notes

- 自動収集された未処理ノート。正式ノート化する前に内容と出典を確認する。
