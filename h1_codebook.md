# H1 codebook: topic categories

As of 21 December 2026 · Yuri Irrgang

## Coding rules

Each BERTopic topic (after merging, step 4c) gets exactly one category, defined by subject.

1. **Blind to East and West.** Assign each topic using only its top words and the openings of its representative articles. Do not look at East/West shares (`topics_per_class`, step 6) until every topic has a category.
2. **Main subject decides.** If a topic touches several categories, code what most of its representative articles are mainly about.
3. **Fixed before coding.** The categories and the border cases are fixed before assignment starts. A new border case found while coding is added below with its decision and reason, and applied to all topics.
4. **Record per topic:** label, category, interpretable (yes/no), and a short note for unclear cases.

## Categories

Fourteen categories: six named in H1, eight exploratory.

| Category | Role | Topics mainly about … |
| --- | --- | --- |
| Politics | H1 | party politics, elections and results, coalitions and government formation, parliament, government and opposition at federal and state level; the AfD when the topic is about elections or coalitions |
| Extremism | H1 | right-wing and left-wing extremism, Reichsbürger, terrorism of any ideology (e.g. Islamist attacks), extremist groups and their prosecution; the AfD when the topic is about the ban debate |
| Protest | H1 | demonstrations and protest movements (e.g. farmers' protests, demonstrations against the far right) |
| Economy | H1 | companies, industry, trade, the economic situation, energy (prices, supply, renewables) |
| Culture | H1 | arts and culture: exhibitions, fairs (e.g. book fairs), concerts, literature, film, theatre |
| Science | H1 | research and scientific findings |
| Finance | Exploratory | stock markets, banks, central banks and interest rates, the public budget and debt rules |
| Social policy | Exploratory | pensions, Bürgergeld and other benefits, care, strikes and wage disputes |
| Migration | Exploratory | asylum, refugees, deportations, migration policy |
| Climate | Exploratory | climate change and climate policy; floods |
| Foreign affairs | Exploratory | other countries, international relations, wars abroad (e.g. Ukraine, Middle East) |
| Health policy | Exploratory | health care, hospitals, medicines, health insurance |
| Justice | Exploratory | crime, police, courts and the justice system |
| Other | Exploratory | everything else, e.g. religion and sport |

## H1, restated

Articles about East German states are more concentrated in **politics, extremism and protest**, and less in **economy, culture and science**, than articles about West German states. The other eight categories are exploratory: their East–West differences are reported without a prior expectation.

Finance is separate from economy, so stock markets, banks and the public budget do not count towards "economy" in the H1 test.

## Border cases

Decided by Yuri on 21 December 2026. Where a border case and a category definition above disagree, the border case applies.

| Case | Category |
| --- | --- |
| AfD: elections, coalitions | Politics |
| AfD: ban debate | Extremism |
| AfD classified as extremist by the Verfassungsschutz | Extremism |
| Terrorism (any ideology) | Extremism (no separate category) |
| Politically motivated crimes (e.g. attacks on politicians, antisemitic crimes) | Extremism |
| Antisemitism as a subject, not as crime | Extremism |
| Crime, police | Justice |
| Stock markets, banks | Finance |
| Energy (prices, supply, renewables) | Economy |
| Agriculture | Economy |
| Technology and AI | Science if it is about the development of the technology itself; finance if it is about companies, factories etc. |
| Transport (Deutsche Bahn, Deutschlandticket, air travel) | Other; economy if it is about a case like Boeing's series of accidents |
| Strikes, wage disputes | Social policy |
| Education (schools, PISA, apprenticeships) | Social policy |
| Housing and rents | Social policy |
| Floods | Climate |
| Other weather and natural events (storms, snow, heat) | Climate |
| Climate research (e.g. temperature records, glaciers) | Science |
| Medical research (e.g. vaccines, viruses) | Health policy |
| Bundeswehr, defence, arms industry (e.g. Rheinmetall) | Politics |
| History and remembrance (GDR, Nazi era) | Culture |
| Media and public broadcasting | Culture |
| Sport | Other |

## For the test

About 1,700 articles are assigned (563 East), so some categories will be small. If expected cell counts are too low for the chi-square test, small exploratory categories may be combined for the test only; all categories are still reported descriptively.
