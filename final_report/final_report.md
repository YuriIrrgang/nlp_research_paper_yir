# The portrayal of East Germans in the German Tagesschau - Yuri Irrgang

## Introduction

West Germans seem to place little importance on the origin of someone being West German or East German (Bertelsmann Stiftung, 2020). Yet, citizens of the former German Democratic Republic (GDR) and even younger generations born in the ‘New States’ of the German Federal Republic, see their East German origin to be of significant influence on their lives. This continued feeling of difference is reflected in the numerous statistical investigations done on Germany every year. Economically, the average per-person income in East Germany almost always lies below that in West Germany (Hans Böckler Stiftung, 2024). Socially, the population in New States has decreased by 16% in comparison to the western federal states recording a 10% increase in population (Destatis, 2025). 

Yet there has also been a growing concern that the differences between East and West Germans are embedded and thus sustained by the ways East Germany is being framed in public media. An extensive study by the Mitteldeutscher Rundfunk (MDR), the public broadcaster for central Germany, and the University of Leipzig on the press coverage of East Germany from 1990 to now (31.03.2025) found that in articles, where the term “ostdeutsch*” was used, words related to right-wing ideology were heaviliy overrepresented (Studie, 2025). More positive terms in combination with the word “ostdeutsch*” seem extremely rare across the extensive corpus of more than 321 million German articles analysed for this study.
The following paper aims to see whether this discrepancy between the topics reported on for East Germany and West Germany also holds true for news reported by the German Tagesschau, the central news portal of Germany: 

Does Tagesschau cover East German states through different topics and collective labels than West German states?

Using the Awesome Tagesschau dataset from Hugging Face, the following hypotheses will be tested: 

**H1** (topic agenda): articles about East German states are more concentrated in politics, extremism and protest, and less in economy, culture and science, than articles about West German states. 
**H2** (collective label): East German states are more often described as a bloc: articles about them use “ostdeutsch*” or “der Osten” far more often that articles about West German states use “westdeutsch*” or “der Westen”. 

## Data
The Awesome Tagesschau dataset consists of a total of 56,896 news articles and was constructed through a crawling process using the Tagesschau API. Although the data ranged from 2005 - 2025, only the years 2023-2025 were used. This is to prevent the skewed article per year distribution to influence the hypotheses tested. Articles only of type `story` were kept to ensure the news being reported on are in the flow text format. The stories were deduplicated by their ‘externalId’ and those tagged with ‘ausland’ in the ‘ressort’ variable were dropped to ensure the articles only contained content on Germany. 2,016 articles didn’t report any desk and were live blogs, mostly on the Ukraine and Israel war or other foreign developments. One thing that should be noted, especially with regard to H1, the year 2024 saw three state elections in East Germany. (Sentence on doing the test in 2023 to ensure effect is not only because of state elections).

## Method
### State Assignment
To classify whether an article is about an East or West German state, both editor tags and article leads (topline, title and first sentence) were used. An article is East (West) if all states named in the two are East (West) states, with at most three states. A gazeteer was created with the help of an LLM to list state names, their genitives, adjectives, demonyms and cities within a state that have a population of more than 100,000 (Destatis, 31 December 2023) plus Schwerin mapped to the respective state they’re in. Further, context-only forms are written for the cities “Halle, Essen, Münster, Siegen, Hagen”, as they all have additional meanings in the German language. The city of “Karslruhe” is excluded in the city to state mapping as this is where the federal court lies. An article mentioning Karslruhe therefore often refers to federal court decisions. Berlin has been assigned as neutral and Berlin-only articles have thus been excluded. 

Of the 140 unique editor tags, 125 mapped to a state. Together with the lead based assignment, 1,697 of 18,665 articles were assigned with a state. 563 articles were tagged as reporting on exclusively East German states, 1,134 on excluvisely West German states.  To validate state assignment, 150 articles were checked by a human to see if an article is really about the assigned state. 
| | correct / checked | precision | 95% CI (Wilson) |
|---|---|---|---|
| all | 115 / 150 | 76.7% | 69–83% |
| both tags and lead | 46 / 50 | 92% | 81–97% |
| lead only | 34 / 50 | 68% | 54–79% |
| tags only | 35 / 50 | 70% | 56–81% |
| East | 41 / 52 | 79% | 66–88% |
| West | 74 / 98 | 76% | 66–83% | 

### Pre-processing and Embeddings 
To prepare the articles text for embedding, the variables topline, title, teaser and article text are joined with “.” For all 18,665 articles, every gazeteer term was masked as well as regional collective labels and regional broadcaster names to ensure topics in the topic modelling do not form around regions but subjects. The model used for the embeddings was mixedbread-ai/deepset-mxbai-embed-de-large-v1, which has a maximum sequence length of 512. Embeddings were run on MacBook GPU with a batch size of 16 which took 47 minutes. 

After the embeddings were done it was found that 90.5% of the texts in the corpus exceed the 512 token limit, meaning the embeddings rest on 39.1% of all tokens. However, as news articles follow an inverted pyramid in their narration, meaning important information is placed within the first paragraphs of the article, no further chunking was performed. 

### Topic Modeling 
For the topic modelling, BERTopic was fitted on one document per topic and run. Several models were run on different minimum topic sizes to decide on a choice of K. The choice of K was evaluated based on the NPMI coherence score and OCTIS topic diversity plus a final step of human judgement. 

The default BERTopic topic size of 10 produced the second highest coherence score, however the min_topic_size of 25 resulted in the highest coherence score alongside a significant increase in diversity, with a jump from 0.78 to 0.86. The coherence was additionally validated by a human coder judging all final topics as interpretable in the labelling process.

| model | min_topic_size | K | outliers | NPMI | diversity |
|---|---|---|---|---|---|
| BERTopic | 10 (default) | 376 | 24.0% | 0.209 | 0.78 |
| **BERTopic (chosen)** | **25** | **160** | **26.5%** | **0.218** | **0.86** |
| BERTopic | 50 | 84 | 30.2% | 0.207 | 0.90 |
| BERTopic | 100 | 31 | 34.5% | 0.111 | 0.98 |
| LDA | – | 160 | – | 0.039 | 0.87 |

A comparison of the corpus using an LDA basline revealed significantly lower coherence. Looking closely at the top words for every topic, this lower coherence is most likely explained by the combination of words like the following: 

“satelliten, ariane, starlink, ups, tech, weltraumbahnhof, birkenstock, rakete, trägerrakete, kourou”

Although most of them refer to the theme of space, the German shoe brand “Birkenstock” was joined into the topic as well. 

Looking deeper into the topics produced by the BERTopic model also revealed a series of near-duplicates, which were merged following a human evaluation of a heatmap. Because the topic embeddings were very similar, the word view option was used and the decisions were based on the 40 most similar pairs. The merging process reduced the number of topics from 160 to 144, decreased coherence to 0.215 but increased diversity to 0.88. 

After merging topics, 4,942 articles remained as outliers. To not risk the further reduction of data, the outliers were reassigned with BERTopic with the c-tf-idf strategy. An outlier was reassigned only if its similarity to its best topic reached the 10th percentile of the similarities between already assigned articles and their topics (0.119). This successfuly reassigned 2,267 articles and reduced the share of outliers to 14.3%. 

### Labelling
The 144 topics produced by the BERTopic model were handlabelled by a human presented with the topic size, the top 10 words and the openings (300 characters) of three representative articles. Alongside a representative label, the human coder also assigned one of the 14 categories for H1 as set in the h1_codebook.md. 

For H2, the full unmasked texts were searched for containing the collective labels “ostdeutsch*”, “Osten/Ostens” in East articles (as per state assignment) and “westdeutsch*”, “Westen/Westens” in West articles (as per state assignment). The known terms "Nahe(n)/Mittlere(n)/Ferne(n) Osten” and "Westdeutscher Rundfunk” were masked because they refer to neither fields of interest. Groups with up to 100 matching articles were to be checked in full, and larger groups through a random sample of 100. Accordingly, all 61 West articles and a random sample of 100 of the 135 East articles were checked. The number of East articles with a confirmed label was then estimated from the precision found in the sample.

## Validation and Interpretation
### H1
H1 asked whether Tagesschau covers East German states through different topics than West German states. It was predicted that topics in East German states were more focused in politics, extremism and protest and less in economy, culture and science. A few more categories were added in the labelling process (notably before seeing East/West tags) as exploratory categories. To test H1, 471 articles about the East were compared with 939 articles about the West, each sorted into one of the mentioned 14 categories. Overall, the results support H1. 67.5% of the East German articles are either concerned with politics, extremism or protest, whilst the same three topics make up only 39.7% of the West German articles. Further, the combination of economy, culture and science only made up 11.3% in East German articles whilst West German articles saw a slightly higher reporting of these topics with 18.6%. Generally it can also be said that coverage on East Germany itself is much smaller when compared to West Germany, with almost every exploratory category for H1 having less articles. 

| category | East % | West % | difference (points) |
|---|---|---|---|
| Politics | 43.9 | 18.5 | +25.4 |
| Extremism | 20.4 | 17.0 | +3.3 |
| Protest | 3.2 | 4.2 | −1.0 |
| Economy | 8.7 | 13.8 | −5.1 |
| Culture | 1.5 | 1.9 | −0.4 |
| Science | 1.1 | 2.9 | −1.8 |
| Finance | 0.8 | 2.8 | −1.9 |
| Social policy | 3.6 | 6.0 | −2.4 |
| Migration | 3.0 | 5.1 | −2.1 |
| Climate | 4.5 | 6.8 | −2.4 |
| Foreign affairs | 0.8 | 2.1 | −1.3 |
| Health policy | 0.8 | 3.8 | −3.0 |
| Justice | 4.7 | 3.0 | +1.7 |
| Other | 3.0 | 12.0 | −9.1 |

However, as Table 3 also reveals, H1 is supported almost entirely through politics. This can be traced back to the 2024 state elections that took place in Saxony, Thuringia and Brandenburg. A robustness check was therefore done on 2023 only, to see whether the drastic effect applies outside of election periods. 

| check | East / West | P + E + P | E + C + S |
|---|---|---|---|
| single-state only | 412 / 852 | 64.3% vs. 40.5%, p < 0.001 | 12.9% vs. 19.8%, p = 0.003 |
| outliers left out | 379 / 780 | 65.7% vs. 36.5%, p < 0.001 | 12.1% vs. 19.9%, p = 0.001 |
| **2023 alone** | **98 / 375** | **50.0% vs. 42.4%, p = 0.22** | **18.4% vs. 22.1%, p = 0.50** |

Whilst the robustness check also shows a disparity between the coverage of politics, extremism and protest between the East (50%) and the West (42.4%), it is much smaller and less drastic than when including the election year 2024. 

### H2
To confirm that East German states are more often described as a bloc, articles were searched for collective labels with a sample being validated by a human coder. Through the coding process itself it was already found that the search for collective labels was more accurate (87%) amongst East matching articles, whilst the West labels in articles were much more ambigious, often referring to the geopolitical West, rather than the West of Germany. 

| check | East | West | p |
|---|---|---|---|
| all assigned articles | 20.8% (117 of 563) | 3.2% (36 of 1,134) | < 0.001 |
| single-state only | 16.9% (84 of 497) | 2.5% (26 of 1,041) | < 0.001 |
| 2023 alone | 20.2% (25 of 124) | 5.0% (23 of 456) | < 0.001 |

Unlike H1, H2 is clearly supported and also holds in 2023, a year without East state elections. Even at the lower end of the East precision interval (79%), the East share would be about 19%, still about six times the West share. Multi-state East articles use the label more (20.8% overall vs. 16.9% single-state), consistent with the East being written about as a bloc.

## Exploratory 
After the confirmatory findings for H2, an exploratory analysis was made to look at the topics of articles that use the collective terms “ostdeutsch*” and “westdeutsch*”.
| category | ostdeutsch\* only | westdeutsch\* only | both | all articles |
|---|---|---|---|---|
| Politics | 45.1% | 28.7% | 29.6% | 14.0% |
| Social policy | 10.2% | 20.0% | 31.6% | 10.1% |
| Culture | 3.8% | 6.2% | 10.2% | 2.0% |
| Economy | 12.6% | 15.0% | 14.3% | 15.8% |
| Foreign affairs | 3.0% | 11.2% | 2.0% | 16.5% |

Table 6 reveals 134 of the 223 articles using “westdeutsch*” also use “ostdeutsch*”, which points to a direct comparison being made within the article. However only 24% of the 552 “ostdeutsch*” articles, only 24% also use “westdeutsch*”. “Westdeutsch” therefore mostly appears as the comparison point for East, supporting H2. 

Limitations
When initially choosing the Awesome Tagesschau dataset it was not clear, to what extent the data is complete. Only after the data processing it was found that a lot of the articles lacked a ressort (desk) tag, which left some articles concerned with foreign affairs in the final dataset. 

The data preparation and the state assignment also significantly reduced the size of the dataset used for the final analysis. Only after starting the project however it was found that the Tagesschau API is actually accessible for all, with a limitation of 60 requests per hour. Unfortunately, this limit on calls would have also resulted in not enough data points. A future retrial of the experiment however could find significant success with increasing the amount of data available for analysis and not limit it to three years in which one was a significant election year in East Germany.  

Further, a lot of human coding and evaluation was performed throughout this experiment pipeline. To ensure the decisions of one human coder are correct, a future experiment should include a second coder as to measure the agreement between the two. 

## Conclusion 









## References: 
Statistisches Bundesamt (2025) 35 Jahre Deutsche Einheit: Bevölkerung seit 1990 um 3,8 Millionen Menschen gewachsen. Available at: https://www.destatis.de/DE/Presse/Pressemitteilungen/2025/08/PD25_N047_12.html (Accessed: 22 December 2026).

Hans Böckler Stiftung (2024) Die ökonomische und soziale Situation Ostdeutschlands. Available at: https://www.boeckler.de/de/auf-einen-blick-17945-die-okonomische-und-soziale-situation-ostdeutschlands-17949.htm (Accessed: 22 December 2026).

Kopplin, M. and Jacobs, O. (2025) ‘ES IST KOMPLIZIERT... Der Osten in den Medien’. Available at: https://www.mdr.de/nachrichten/deutschland/gesellschaft/dossier-ostdeutschland-in-den-medien-100.pdf (Accessed: 22 December 2026)

stefan-it/awesome-tagesschau · Datasets at Hugging Face (2025). Available at: https://huggingface.co/datasets/stefan-it/awesome-tagesschau (Accessed: 22 December 2026).

Bertelsmann Stiftung (2021) Studie - 30 Jahre danach: Ost und West uneins über Deutsche Einheit. Available at: https://www.bertelsmann-stiftung.de/en/themen/aktuelle-meldungen/2020/september/30-jahre-danach-ost-und-west-uneins-ueber-deutsche-einheit (Accessed: 22 December 2026).
