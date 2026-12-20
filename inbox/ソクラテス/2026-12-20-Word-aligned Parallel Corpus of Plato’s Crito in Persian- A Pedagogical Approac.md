---
source: "https://www.semanticscholar.org/paper/d68839aec1cd94903487c123f0f19653b3acab4c"
title: "Word-aligned Parallel Corpus of Plato’s Crito in Persian: A Pedagogical Approach to Digital Annotations"
author: "Farnoosh Shamsian, F. Rahimi, A. Sarabi, Nima Mohammadi, Kimia Nikpoor, Shouresh Assimi"
year: "2025"
publication: "Journal of Open Humanities Data"
download: "https://openhumanitiesdata.metajnl.com/articles/398/files/69452c0ad1e12.pdf"
pdf: "https://openhumanitiesdata.metajnl.com/articles/398/files/69452c0ad1e12.pdf"
captured_at: "2026-12-20T11:55:37Z"
updated_at: "2026-12-20T11:55:37Z"
capture_tool: "scrapem"
source_name: "semanticscholar"
keyword: "ソクラテス"
query: "Plato Crito"
tags:
  - "古代哲学"
  - "倫理学"
  - "問答法"
status: raw
---

# Word-aligned Parallel Corpus of Plato’s Crito in Persian: A Pedagogical Approach to Digital Annotations

- 著者: Farnoosh Shamsian, F. Rahimi, A. Sarabi, Nima Mohammadi, Kimia Nikpoor, Shouresh Assimi
- 年: 2025
- 掲載情報: Journal of Open Humanities Data
- 情報源: [semanticscholar](https://www.semanticscholar.org/paper/d68839aec1cd94903487c123f0f19653b3acab4c)
- ダウンロード: https://openhumanitiesdata.metajnl.com/articles/398/files/69452c0ad1e12.pdf
- PDF: https://openhumanitiesdata.metajnl.com/articles/398/files/69452c0ad1e12.pdf

## Obsidian Links

- 研究動向: [[ソクラテス-現代研究動向]]
- キーワード: [[ソクラテス]]
- 関連分野: [[古代哲学]]
- 関連分野: [[倫理学]]
- 関連分野: [[問答法]]
- 関連タグ: #古代哲学 #倫理学 #問答法

## Abstract

取得したページに要旨は含まれていない。

## Citation

DOI: 10.5334/johd.398

## PDF Text

Word-aligned Parallel
Corpus of Plato’s Crito in
Persian: A Pedagogical
Approach to Digital
Annotations

DISCUSSION PAPER

FARNOOSH SHAMSIAN
FARSHID RAHIMI

AYLAR MAHMOUDZADEH SARABI
NIMA MOHAMMADI
KIMIA NIKPOOR

SHOURESH ASSIMI
*Author affiliations can be found in the back matter of this article

ABSTRACT
In this paper, we present a parallel corpus of Ancient Greek-Persian texts of Plato’s
Crito, based on learners’ translations. This data has been developed through a corpusdriven approach to teaching Ancient Greek using digital annotations and parallel corpora, focused on providing resources for Persian speakers who want to read
Greek text directly rather than relying on indirect translations from English or other languages. We report on the process and results of a translation course that sought to train participants who had elementary-level knowledge of Ancient Greek to be able to use digital annotations to comprehend and translate the Greek source text. We discuss the development process of the three revised translations aligned at the token level, the wide variety of how the source text is rendered in Persian, the audiences they are intended for, and the ways they are structured. Moreover, we also present the five learners’ translations behind these versions. Through comparison of the datasets, it becomes possible to track the learners’ progress over time and to see how their work contributed to the shaping of the final texts. The datasets introduced in this paper consist of the initial translations of the learners as well as the three revised versions as final results of the course, aligned to the Greek source text at the token level. The corpus also includes English and German translations aligned at the sentence level.

CORRESPONDING AUTHOR:
Farnoosh Shamsian
Institute for Applied
Linguistics and Translatology,
Leipzig University, Leipzig,
Germany farnoosh.shamsian@unileipzig.de

KEYWORDS: digital classics; parallel corpora; translation alignment; historical language pedagogy; low-resource languages
TO CITE THIS ARTICLE:
Shamsian, F., Rahimi, F.,
Sarabi, A. M., Mohammadi,
N., Nikpoor, K., & Assimi,
S. (2025). Word-aligned
Parallel Corpus of Plato’s Crito in Persian: A Pedagogical
Approach to Digital
Annotations. Journal of Open
Humanities Data, 11: 78, pp. 1–10. DOI: https://doi.
org/10.5334/johd.398

(1) CONTEXT AND MOTIVATION
Although the Persian-speaking world has long been influenced by the language and culture of Ancient Greece through centuries of cultural exchange, the Ancient Greek source texts are not easily accessible in Persian. Hellenic studies is not an established discipline in any Persianspeaking academic institution, and therefore, very few Persian speakers are familiar with the
Ancient Greek language. Not surprisingly, the vast majority of Persian translations of Ancient
Greek texts have been done indirectly through mediating texts in English, French, or German rather than directly from Ancient Greek to Persian. However, many of these texts are culturally significant and have been studied extensively through indirect translation, to the point that there are often multiple indirect translations available of a single text. Meanwhile, indirect translations are often more prone to misunderstandings and errors, such as in cases of polysemy in the source or mediating texts (Palladino et al., 2022). As a result, indirect translations could fundamentally alter how Ancient Greek literature has been understood by Persian-speaking readers who must rely on them.
Given this background, it is crucial for Persian speakers to have access to the original Greek texts rather than relying on indirect translations. Achieving this goal requires the establishment of a new discipline from the ground up, that is, bootstrapping the study of the Ancient Greek language in Persian, which is a long and resource-intensive process. Meanwhile, the use of digital tools and annotations has the potential to significantly accelerate the advancement of our interpretive skills and change how we see and understand historical texts in a multilingual setting (Crane et al., 2019). This is particularly important in low-resource languages such as Persian. In addressing the scarcity of pedagogical resources for learning Ancient Greek in
Persian, we focused on open educational resources that could be localized relatively easily and are largely independent of the learners’ first language.
This paper describes the results of a course focused on the translingual use of digital annotations.
Rather than using conventional methods of teaching Ancient Greek, which usually rely on structured grammar instruction and vocabulary memorization, we concentrated on training participants to use digital annotations to decode the Greek text. We relied heavily on digital tools to compensate for the lack of teaching materials, such as digitized lexicons, treebanks,
Didakta grammar annotations (Shamsian & Smyth, 2024), the Ugarit translation alignment tool (Yousef et al., 2022), and openly available translations and commentaries in English and
German.
Treebanks are especially valuable for bootstrapping the study of Ancient Greek in low-resource languages, as they offer high scalability and a corpus that grows continuously. Many projects are continually developing larger and more accurate treebanks for Ancient Greek. For instance, the GLAUx trees currently contain over 27 million Ancient Greek words (Keersmaekers, 2021), while the Opera Graeca Adnotata corpus includes fully annotated texts totaling more than 40
million tokens, providing a vast resource for pedagogical purposes (Celano, 2024).
The pedagogical application of digital annotations and translation alignment is not without precedent. Using treebanks in the classroom to teach Ancient Greek has been shown to be a successful educational strategy for English speakers, encouraging students to pay closer attention to the source text (Gorman, 2020; Mambrini, 2016). Furthermore, the effect of using translation alignment on vocabulary learning has been investigated by Maryam Foradi at the University of Leipzig, who demonstrated that translation alignment enhances vocabulary learning by providing contextual information for each word and by promoting incidental learning in modern languages (Foradi, 2020). Moreover, Ugarit translation alignment tool has been used in the classroom to teach classical languages, where it has proven to be an effective tool for enabling learners to examine words within their contextual environment, resulting in a deeper semantic understanding of the text through structured comparison (Palladino, 2020).
The main motivation behind this study has been to employ digital annotations translingually as pedagogical tools for bootstrapping the study of Ancient Greek and improving the accessibility of Ancient Greek source texts in low-resource languages, such as Persian, for those who have not mastered the language. The goal of the project has been to demonstrate that digital annotations can help participants with a low level of source language proficiency produce translations that

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

2

exhibit a much higher level of accuracy in representing the source text when compared to indirect translations.
Moreover, this project set out to train annotators to produce translations aligned at the token level with high accuracy, thereby expanding the still extremely limited parallel corpora of
Ancient Greek–Persian. It is also noteworthy that, since the entire course relied exclusively on digital annotations, its final translations can themselves be used as pedagogical resources. In this way, the process establishes a self-reinforcing cycle of improvement, gradually expanding the available resources for the study of Ancient Greek texts in Persian.

(2) DATASET DESCRIPTION
We present datasets that consist of the Persian translations of Plato’s Crito by students, as well as three final versions that combine their efforts, all aligned at the sentence and token level.
The repository includes the Ancient Greek text of Plato’s Crito (Burnet edition), five Persian translations produced by students and aligned at the token level using Ugarit, three finalized
Persian translations revised under the supervision of the instructor with token-level alignment and accompanied by UD treebanks, two English translations (Jowett and Fowler) and one
German translation (Schleiermacher) aligned at the sentence level, and a Greek–Persian wordlist covering all unique Greek lexical occurrences in Crito.
The files included in the repository are as follows:
•

Student translations aligned at sentence-level

•

Token-level alignment of student translations extracted from Ugarit

•

Three finalized Persian translations aligned at the sentence level:

•

Finalized Persian translations aligned at the word level to the UD treebanks:

Files and formats: crito_sentence_alignments_student_translations.csv, crito_sentence_
alignments_student_translations.xlsx
The files include the Greek source text aligned at the sentence level with five Persian student translations, English translations of Jowett and Fowler, and the German translation of Schleiermacher. The line numbers are the treebank sentence IDs followed by the Stephanus paginations.
Both CSV and XLSX formats are provided to ensure compatibility and proper right-to-left rendering of Persian text, while the content remains identical across formats.
Files and formats: student_alignments_ugarit.zip (includes JSON files, grouped by translator’s name)
This ZIP file contains the word-level alignments produced by the students during the course on Ugarit, and is organized into five folders, each labeled with the student’s
Ugarit user ID and last name. Each JSON filename within the folders corresponds to the alignment identifier on Ugarit.
Files and formats: crito_finalized_translations_sentence_alignment.csv, crito_finalized_
translations_sentence_alignment.xlsx
The files include the three revised Persian translations aligned at the sentence level with the Greek source text. The translations are titled as primary translation, secondary translation, and literal translation.
The line numbers are the same as the line numbers of the student translations, which is a combination of the treebank sentence IDs followed by the Stephanus paginations.
Similarly, files are available in CSV and XLSX formats with identical contents.
Files and formats: crito_finalized_translations_treebank_word_alignment.csv, crito_finalized_translations_treebank_word_alignment.xlsx
The data consists of word-level alignments of the three finalized Persian translations to
Universal Dependency trees of the Ancient Greek source text. We used the treebanks provided by the Pedalion project, which were automatically generated and manually corrected by Yoran Joosten, Toon Van Hal, and Alek Keersmaekers (Pedalion Trees, n.d.)

The alignments are produced by a single annotator according to the following guidelines available on Zenodo:

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

3

Shamsian, F. (2023). Alignment Guidelines for Greek-Persian. Zenodo. https://doi.
org/10.5281/ZENODO.8039931
•

Greek-Persian wordlist:

Files and formats: crito_greek_persian_wordlist.csv, crito_greek_persian_wordlist.xlsx
This file lists all lemmas from Crito, with both Greek and Persian provided in lemmatized form.

REPOSITORY LOCATION
Shamsian, F., Assimi, S., Mahmoudzadeh Sarabi, A., Mohammadi, N., Nikpour, K., & Rahimi,
F. (2023–2024). Word-aligned Parallel Corpus of Plato’s Crito in Persian [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.17607620
The word-aligned student translations are included in the Zenodo repository as JSON files; however, they are also visualized in each learner’s profile on Ugarit:
Shouresh Assimi: https://ugarit.ialigner.com/userProfile.php?userid=50956
Aylar Mahmoudzadeh Sarabi: https://ugarit.ialigner.com/userProfile.php?userid=63464&tgid=9576
Nima Mohammadi: https://ugarit.ialigner.com/userProfile.php?userid=52434&tgid=9362
Kimia Nikpour: https://ugarit.ialigner.com/userProfile.php?userid=52378
Farshid Rahimi: https://ugarit.ialigner.com/userProfile.php?userid=50932&tgid=9727

REPOSITORY NAME
Zenodo, Ugarit

OBJECT NAME
crito_sentence_alignments_student_translations crito_finalized_translations_sentence_alignment crito_finalized_translations_treebank_word_alignment crito_greek_persian_wordlist student_alignments_ugarit

FORMAT NAMES AND VERSIONS
CSV, XLSX, JSON

CREATION DATES
Start of the project: 2022-02-04, end of the translation phase: 2023-06-23.

DATASET CREATORS
Farnoosh Shamsian: Dataset curation, supervision, conceptualization, writing – original draft, methodology.
Farshid Rahimi: Dataset creation.
Aylar Mahmoudzadeh Sarabi: Dataset creation.
Nima Mohammadi: Dataset creation.
Kimia Nikpoor: Dataset creation.

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

4

Shouresh Assimi: Dataset creation.

LANGUAGE
Ancient Greek, Persian, English, German.

LICENSE
Creative Commons Attribution 4.0 International.

PUBLICATION DATE
First release of the student translation: 2023-08-22, first release of the final translations:
2024-08-07.

(3) METHOD
The translations discussed in this paper are the results of a training course designed to equip translators with digital resources to better comprehend and translate the Ancient Greek text of Plato’s Crito, conducted with five participants. Although none of the participants had any formal education in Ancient Greek, they possessed elementary knowledge of the language.
All participants had previously completed a 30-hour course in Homeric Greek, taught by the same instructor, which was similarly based on digital and open-source pedagogical materials
(Shamsian & Crane, 2022). Both the introductory course in Homeric Greek and the Crito translation course were held online in Persian as part of the doctoral project of Farnoosh
Shamsian at Leipzig University (Shamsian, 2025).
The primary aim of the course was to advance elementary learners’ understanding of Greek syntax without focusing on morphology, and to enable interaction with Greek source texts as early as possible through digital tools and resources. We used Ugarit for translation alignment as both an assessment and evaluation tool, as well as a reading environment. Ugarit is a free, open-source web application for manually annotating parallel texts. It can be used to produce and visualize bilingual and trilingual translation alignments at the token level (Yousef et al.,
2022). Throughout the course, we used Ugarit as a reading environment to visualize the Greek text aligned with the English translation. Additionally, the participants used Ugarit to align their Persian translations with the original Greek text at the token level.
We also used Didakta Grammar for Annotation as a grammar reference. Didakta Grammar for
Annotation is a localizable grammar reference for annotating grammatical complexities not covered in treebanks. Didakta was developed by reformulating H. W. Smyth’s Greek Grammar for Colleges (1920) and is available in English, Persian, Kurdish, and Portuguese (Shamsian et al., 2024). We used the Persian translation of Didakta, which is openly accessible on Zenodo
(Shamsian & Smyth, 2024).
Furthermore, we have made extensive use of treebanks. Dependency trees employ uniform tags to describe Ancient Greek text; therefore, learners could engage more actively with the text by learning how to comprehend and apply dependency trees, regardless of their first language.
We used the treebanks visualized in Beyond Translation as part of the Perseus Digital Library
(Crane et al., 2025), as well as in spreadsheet form to add more annotations, such as the unique identifiers from Didakta Grammar for Annotation and translation alignment.
In addition, we used digitized versions of print sources such as lexicons and commentaries.
We had access to the machine-readable texts of LSJ, as well as several translations in English and other languages; however, due to accessibility limitations in Iran, our sources were mostly confined to those in the public domain. For lexicon and morphological annotations, we relied on the Perseus Digital Library. Two English translations by Harold North Fowler et al. (1966)
and Benjamin Jowett (1909) aligned at the sentence level were provided to the participants, as well as the German translation of Schleiermacher (1910). Although most participants did not know German, they were able to use Schleiermacher’s translation through machine translation.
Surprisingly, the machine-translated results of Schleiermacher’s German translation into
English via DeepL (available at http://deepl.com) proved even more useful than some of the
English translations we had, as they aligned better with the Ancient Greek text. We frequently

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

5

used machine translation to access German sources for comparison, however, all participants were able to access the English sources directly or with minimal use of dictionaries and did not require English-Persian machine translation. As for commentaries, those in English by J. Adam
(1888) and Chris Emlyn-Jones (1999) were consulted.
The course was conducted online with weekly meetings. Participants were assigned sections of Plato’s Crito to translate and align at the word level using Ugarit. Before beginning their translations, all available resources for the assigned sections, including treebanks, commentaries, and related materials, were introduced and made accessible to them. Each week, participants translated and aligned their sections and received feedback during the weekly meetings on both translation and alignment. At the end of the course, they were allowed to review and revise their own translations, focusing especially on their initial translations of the first sentences of the text, which were translated early in the course. These revisions then became the basis for collective discussions aimed at making decisions regarding the translation of key terms
(Shamsian, 2025).
Although the original strategy was to create a single consolidated translation, it was ultimately decided to develop three distinct translations, each tailored to a different audience. The first is a primary translation intended for the general reader; in this version, the majority of Platonic terms are rendered in Persian using the most common terminology, often derived from the
Arabic and Islamic philosophical tradition. The second is a literal translation, designed for language learners, which prioritizes the representation of Greek grammar and form. In this version, the text is less fluid, and terms are more frequently transcribed rather than translated into Persian, aiming to encourage readers to explore their meanings and usage through external resources. The third translation emerged from debates over terminology and incorporates alternative renderings, including neologisms coined either by the participants themselves or by contemporary translators of Ancient Greek texts into Persian.
In the final stage, the three translations were aligned at the word level according to a set of guidelines developed and applied by a single annotator, Farnoosh Shamsian. The alignment guidelines are published separately on Zenodo (Shamsian, 2023). In contrast, the studentled alignments produced during the course did not necessarily adhere to a fixed set of rules, although completing alignments was mandatory for all participants. The translations created by the participants were aligned within Ugarit and can be accessed individually through each participant’s profile as well as the exported JSON files in the Zenodo repository, providing a record of their work throughout the course.

(4) RESULTS AND DISCUSSION
The three final translations created in this course were compared both to existing indirect
Persian translations and to a direct translation. As part of the broader project at Leipzig
University, guideline-based alignments of both the indirect and direct translations were conducted to assess differences and similarities. Four indirect Persian translations of Crito are available: by Mohammad Ali Foroughi (Plato, 1938), Hassan Lotfi (Plato, 1979), Javid
Jahanshahi (Plato, 1989), and Lili Golestan (Plato, 2013). The first direct translation of Crito into Persian was published in 2023 by Iman Shafi’-Beyk, after the course had concluded, and was therefore not accessible to participants during their work (Plato, 2023). Sections from these translations were aligned according to the Ancient Greek–Persian alignment guidelines in Ugarit by a single annotator (Shamsian, 2023). The GR-PER guidelines were developed following an approach similar to that used by Palladino and Shamsian for GR-ENG alignments
(Palladino et al., 2023). In this project, translation alignment served as a quantitative measure of semantic correspondence between the Greek source text and the target texts. Although some of the translations are indirect, the mediating translations were not considered, as the focus was on how each version represents the content of the Greek source text.
The results from the alignments of Plato’s Crito section 45d.3–4 in Ugarit are shown in Figure 1.
The figure illustrates that the indirect translations, identified here by the translators’ names as
Lotfi, Jahanshahi, Golestan, and Foroughi, tend to be more communicative and considerably longer than both the direct translation and the course translations. They also contain a larger number of unaligned words in both Greek and Persian, indicating that, according to the

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

6

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

7

Figure 1 Comparison of unaligned words and word count of Persian translations of
Pl. Cr. 45d. 3–4.

alignment guidelines, many Greek words lack a clear semantic counterpart in these versions.
By contrast, the direct translation by Shafi’-Beyk is not only more concise but also exhibits a substantially lower number of unaligned words in both languages, suggesting a high level of semantic correspondence between the Greek source and the Persian translation. The three translations created in the course, referred to as the primary, secondary, and literal translations, show results very similar to those of the direct translation. Notably, the literal translation is the only version in which there is no Greek word left unaligned.
The alignments demonstrate a clear distinction between the indirect translations and the rest, indicating that the student-produced translations represent the Greek source text as faithfully as a direct translation, whereas the indirect translations diverge considerably.
It should be emphasized that, while alignment offers a useful quantitative measure of semantic correspondence between the Persian translations and the Greek source text, a closer examination of the translations, particularly regarding certain aspects such as the rendering of key terms and the handling of lexical gaps, requires examining the translations more closely. One particularly consequential issue, which is especially problematic in the indirect translations, concerns the consistency of how certain terms are translated. For instance, the Greek word aretē appears three times in Crito. Examination of the indirect translations shows a lack of a systematic approach, resulting in inconsistent rendering throughout the text, as demonstrated in Table 1.
By contrast, both the direct translation of Shafi’-beyk and the translations created in the course maintain a consistent rendering of aretē throughout; translated to ‫( فضیلت‬virtue) by Shafi’-Beyk as well as the primary and the literal translation, and to ‫( َاراتی�ی‬virtue or excellence) in the secondary translation.
TRANSLATION

FOROUGHI (1938)

LOTFI (1979)

JAHANSHAHI
(1989)

GOLESTAN (2013)

Persian
Equivalent

‫ در�ستی‬،‫ فضیلت‬،‫وظیفه‌�شناسی‬

‫ قابلیت‌های انسانی‬،)‫ ابر‬۲( ‫قابلیت‬

‫ فضیلت‬،)‫ ابر‬۲( ‫در�ستی‬

‫ نیکی‬،)‫ ابر‬۲( ‫پاکدامنی‬

English Glosses

Conscientiousness,
Virtue, Righteousness

Capability (2 times),
Human capabilities

Righteousness
(2 times), Virtue

Chastity (2 times),
Goodness

Further instances of detailed analysis of these translations are discussed in the doctoral dissertation based on this course (Shamsian, 2025). This project highlights the significant impact of digital annotations as open educational resources in enhancing the accessibility of historical languages, exemplified in the translation of Plato’s Crito from Classical Greek into Persian.
The use of digital tools and resources, including UD treebanks, translation alignment, machine translation, and Didakta Grammar for Annotation, has been pivotal in enabling participants

Table 1 Persian translations of all occurrences of the word
Aretē in Plato’s Crito.

with limited knowledge of Ancient Greek to engage with the source text and create translations of much higher quality compared to the indirect versions.

(5) IMPLICATIONS/APPLICATIONS
The data presented here demonstrate the feasibility of a pedagogical approach based on digital annotations to provide tools for deciphering historical texts for learners with limited source language proficiency. While the primary significance of this project lies in its demonstration of promising results for bootstrapping the study of Ancient Greek in a low-resource language such as Persian, it also illustrates the potential of digital methods to generate much-needed high-quality resources, particularly parallel corpora. As the first resource of its kind, this dataset represents an important milestone in providing parallel corpora for Ancient Greek and Persian. The inclusion of student translations offers a unique perspective, allowing us to trace how learners’ engagement with the Ancient Greek text evolved over the course and to track their progress over time. Because the data were produced over the span of more than a year, they provide an opportunity to investigate learners’ approaches to translation and digital annotation diachronically. Each student demonstrated a clear and measurable progression in their translation abilities throughout the duration of the course, which is evident from the comparison between the early and final sentences of their translations of Crito, where the first paragraphs they translated at the beginning of the course differ significantly from the later paragraphs produced once they had gained more experience. In addition, even when students revisited their earlier translations toward the end of the course, the versions aligned in Ugarit during the course have been preserved exactly as originally produced, without retroactive editing. Moreover, comparing initial translations with the final three versions is particularly revealing, both in terms of individual learning trajectories as well as collective decision-making in translation.
Although the project focused on historical language learning, the scope of applications for this dataset extends well beyond its pedagogical use. The alignment results demonstrate that the three word-aligned translations are comparable to documentary philological translations, indicating that the dataset can also serve as a high-quality parallel corpus for a wide range of research purposes. Because the corpus additionally includes two English translations and one
German translation, it is not limited to low-resource settings and provides valuable training data for diverse applications.
The datasets can be used to extract word-to-word correspondences, taking the first steps toward a bilingual lexicon of Ancient Greek to Persian. Furthermore, it can be used to train and evaluate machine translation models. The word-level alignment also provides training data for automatic translation alignment at the word and sentence levels. It should be mentioned that this dataset has already been used in a study by Craig et al. (2023), which evaluates how well current neural models can align Classical Greek and Latin texts with their translations into
English, French, German, and Persian through cross-lingual sentence embeddings.

ACKNOWLEDGEMENTS
We are grateful to Tariq Yousef, the developer of Ugarit, for providing us with technical support.
We also thank our collaborators in the Perseus Digital Library, particularly Gregory Crane and
James Tauber, for their help throughout this project.

FUNDING STATEMENT
The doctoral project of Farnoosh Shamsian at Leipzig University was funded through the
German Academic Exchange Service (DAAD). All participants contributed to this project on a voluntary basis.

COMPETING INTERESTS
The authors have no competing interests to declare.

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

8

AUTHOR CONTRIBUTIONS
Farnoosh Shamsian: Dataset creation, supervision, conceptualization, data curation, writing –
original draft, methodology.
Farshid Rahimi: Dataset creation.
Aylar Mahmoudzadeh Sarabi: Dataset creation.
Nima Mohammadi: Dataset creation.
Kimia Nikpoor: Dataset creation.
Shouresh Assimi: Dataset creation.

AUTHOR AFFILIATIONS
Farnoosh Shamsian orcid.org/0000-0003-3743-4278
Institute for Applied Linguistics and Translatology, Leipzig University, Leipzig, Germany
Farshid Rahimi orcid.org/0009-0008-5453-9331
Department of Philosophy, Allameh Tabataba’i University, Tehran, Iran

Aylar Mahmoudzadeh Sarabi orcid.org/0009-0004-0699-8454
Department of Ancient Culture and Languages, University of Tehran, Tehran, Iran
Nima Mohammadi
Kimia Nikpoor

Shouresh Assimi

orcid.org/0009-0007-2283-0557

orcid.org/0009-0001-6621-2597

orcid.org/0009-0003-6268-9210

REFERENCES
Adam, J. (1888). Platonis Crito. Cambridge University Press.
Celano, G. G. A. (2024). Opera Graeca Adnotata: Building a 34M+ Token Multilayer Corpus for Ancient
Greek. https://doi.org/10.48550/ARXIV.2404.00739
Craig, C., Goyal, K., Smith, D., Shamsian, F., & Crane, G. (2023). Testing the Limits of Neural
Sentence Alignment Models on Classical Greek and Latin Texts and Translations. Fourth Conference on Computational Humanities Research, Paris. https://2023.computational-humanities-research.org/
Crane, G., Jovanovic, N., Foradi, M., Sklaviadis, S., de Luca, M., Shamsian, F., Šoštarić, P., Tauber,
J., Cottrell, K., & Palladino, C. (2019). Confronting Complexity of Babel in a Global and Digital Age.
DH 2019, Utrecht.
Crane, G., Tauber, J., Babeu, A., Cerrato, L., Pletcher, C., Wulfman, C., Kazmierski, S., & Shamsian,
F. (2025). The Sixth Generation of the Perseus Digital Library and a Workflow for Open Philology.
Transformations: A DARIAH Journal, Workflows (Textual data-based workflows), 14780. https://doi.
org/10.46298/transformations.14780
Emlyn-Jones, C. (1999). Crito. Bloomsbury Academic.
Foradi, M. (2020). Engagement with Classical Literature in the Framework of a Citizen Science Project Using
Translation Alignment: Date Accuracy and Pedagogical Effectiveness. Universität Leipzig.
Fowler, H. N., Lamb, W. R. M., & Shorey, P. (1966). Plato in Twelve Volumes: With an English
Translation. Harvard University Press.
Gorman, V. B. (2020). Dependency Treebanks of Ancient Greek Prose. Journal of Open Humanities Data,
6, 1. https://doi.org/10.5334/johd.13
Jowett, B. (1909). The Apology, Phaedo, and Crito of Plato, with introduction, notes and illustrations. P.F.
Collier & son. http://archive.org/details/apologyphaedocri0000plat
Keersmaekers, A. (2021). The GLAUx corpus: methodological issues in designing a long-term, diverse, multi-layered corpus of Ancient Greek. Proceedings of the 2nd International Workshop on Computational
Approaches to Historical Language Change 2021, 39–50. https://doi.org/10.18653/v1/2021.
lchange-1.6
Mambrini, F. (2016). The Ancient Greek Dependency Treebank: Linguistic Annotation in a Teaching
Environment. In G. Bodard & M. Romanello (Eds.), Digital Classics Outside the Echo-Chamber:
Teaching, Knowledge Exchange & Public Engagement (pp. 83–99). Ubiquity Press. https://doi.
org/10.5334/bat.f
Palladino, C. (2020). Reading Texts in Digital Environments: Applications of Translation Alignment for
Classical Language Learning. The Journal of Interactive Technology and Pedagogy, 18. https://cuny.
manifoldapp.org/read/reading-texts-in-digital-environments-applications-of-translation-alignmentfor-classical-language-learning-310daf57-ed21-4150-b5ba-7386399ef905/section/5ae515f9-4e474a1e-a0c6-eb3b5f0b1a03

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

9

Palladino, C., Shamsian, F., & Yousef, T. (2022). Using Parallel Corpora to Evaluate Translations of
Ancient Greek Literary Texts. Journal of Computational Literary Studies. https://doi.org/10.48694/
JCLS.100
Palladino, C., Shamsian, F., Yousef, T., Wright, D. J., d’Orange Ferreira, A., & Dos Reis, M. F.
(2023). Translation Alignment for Ancient Greek: Annotation Guidelines and Gold Standards. Journal of Open Humanities Data, 9, 22. https://doi.org/10.5334/johd.131
Pedalion Trees. (n.d.). The Perseids Project. Retrieved July 24, 2024, from https://perseids-publications.
github.io/pedalion-trees/
Plato (1938). Hekmate Soghrāt va Aflātun (M. A. Foroughi, Trans.). Majles Publishing house.
Plato (1979). Dore-ye Āsāre Aflātun (H. Lotfi, Trans.). Kharazmi.
Plato (1989). Vāpasin Ruzhāye Soghrāt (J. Jahanshahi, Trans.). Porsesh.
Plato (2013). Mohākeme-ye Soghrāt (L. Golestan, Trans.). Markaz.
Plato (2023). Kriton (I. Shafi’-Beyk, Trans.). Tehran: Ney.
Schleiermacher, F. (1910). Platons Apologie und Kriton. Verlag Philipp Reclam.
Shamsian, F. (2023). Alignment Guidelines for Greek-Persian. Zenodo. https://doi.org/10.5281/
ZENODO.8039931
Shamsian, F. (2025). Historical Language Pedagogy through Digital Annotations and Alignment for
Philological Translation of Ancient Greek into Persian [Doctoral dissertation, Leipzig University].
https://nbn-resolving.org/urn:nbn:de:bsz:15-qucosa2-999734
Shamsian, F., & Crane, G. (2022). Open Resources for Corpus-Based Learning of Ancient Greek in
Persian. The Journal of Interactive Technology and Pedagogy, 21 (Open Educational Resources).
https://cuny.manifoldapp.org/read/open-resources-for-corpus-based-learning-of-ancient-greek-inpersian/section/2a96a89e-a4f8-4d47-bf78-f1d9a5b671bd
Shamsian, F., Crane, G., & Rahimi, F. (2024). Adapting Digital Annotations for Teaching Ancient Greek in Persian. DH Benelux 2024, Leuven, Belgium.
Shamsian, F., & Smyth, H. W. (2024). Didakta Grammar for Annotation (Persian). Zenodo. https://doi.
org/10.5281/ZENODO.11216819
Smyth, H. W. (1920). A Greek Grammar for Colleges. American Book Company. http://www.perseus.tufts.
edu/hopper/text?doc=Perseus:text:1999.04.0007
Yousef, T., Palladino, C., Shamsian, F., & Foradi, M. (2022). Translation Alignment with Ugarit.
Information, 13(2), 65. https://doi.org/10.3390/info13020065

Shamsian et al.
Journal of Open
Humanities Data
DOI: 10.5334/johd.398

10

TO CITE THIS ARTICLE:
Shamsian, F., Rahimi, F.,
Sarabi, A. M., Mohammadi,
N., Nikpoor, K., & Assimi,
S. (2025). Word-aligned
Parallel Corpus of Plato’s Crito in Persian: A Pedagogical
Approach to Digital
Annotations. Journal of Open
Humanities Data, 11: 78, pp. 1–10. DOI: https://doi.
org/10.5334/johd.398
Submitted: 07 October 2025
Accepted: 01 December 2025
Published: 19 December 2025
COPYRIGHT:
© 2025 The Author(s). This is an open-access article distributed under the terms of the Creative Commons
Attribution 4.0 International
License (CC-BY 4.0), which permits unrestricted use, distribution, and reproduction in any medium, provided the original author and source are credited. See http://
creativecommons.org/licenses/
by/4.0/.
Journal of Open Humanities
Data is a peer-reviewed open access journal published by
Ubiquity Press.

## Notes

- 自動収集された未処理ノート。正式ノート化する前に内容と出典を確認する。
