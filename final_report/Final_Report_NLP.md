# The portrayal of East Germans in the German Tagesschau - Yuri Irrgang

## Introduction

West Germans seem to place little importance on the origin of someone being West German or East German (Bertelsmann Stiftung, 2020). Yet, citizens of the former German Democratic Republic (GDR) and even younger generations born in the ‘New States’[^1] of the German Federal Republic see their East German origin to be of significant influence on their lives. This continued feeling of difference is reflected in the numerous statistical investigations done on Germany every year. Economically, the average per-person income in East Germany almost always lies below that in West Germany (Hans Böckler Stiftung, 2024). Socially, the population in New States has decreased by 16% in comparison to the western federal states recording a 10% increase in population (Statistisches Bundesamt, 2025).

Yet there has also been a growing concern that the differences between East and West Germans are embedded and thus sustained by the ways East Germany is being framed in public media. An extensive study by the Mitteldeutscher Rundfunk (MDR), the public broadcaster for central Germany, and the University of Leipzig on the press coverage of East Germany from 1990 to now (31.03.2025) found that in articles where the term “ostdeutsch\*” was used, words related to right-wing ideology were heavily overrepresented (Kopplin and Jacobs, 2025). More positive terms in combination with the word “ostdeutsch\*” seem extremely rare across the extensive corpus of more than 321 million German articles analysed for this study.

The following paper aims to see whether this discrepancy between the topics reported on for East Germany and West Germany also holds true for news reported by the German Tagesschau, the central news portal of Germany:

> ***Does Tagesschau cover East German states through different topics and collective labels than West German states?***

Using the *Awesome Tagesschau* dataset from Hugging Face (stefan-it/awesome-tagesschau, 2025), the following hypotheses will be tested:

**H1 (topic agenda):** *articles about East German states are more concentrated in politics, extremism and protest, and less in economy, culture and science, than articles about West German states.*

**H2 (collective label):** *East German states are more often described as a bloc: articles about them use “ostdeutsch\*” or “der Osten” far more often than articles about West German states use “westdeutsch\*” or “der Westen”.*

## Data

The *Awesome Tagesschau* dataset consists of a total of 56,896 news articles and was constructed through a crawling process using the Tagesschau API. Although the data ranged from 2005 - 2025, only the years 2023-2025 were used, with the data ending in May 2025. This is to prevent the skewed articles-per-year distribution from influencing the hypotheses tested. Articles only of type `story` were kept to ensure the news being reported on is in the flow text format. The stories were deduplicated by their ‘externalId’ and those tagged with ‘ausland’ in the ‘ressort’ variable were dropped to ensure the articles only contained content on Germany. 2,061 articles didn’t report any desk and were mostly live blogs on the Ukraine and Israel war or other foreign developments. One thing that should be noted, especially with regard to H1, is that the year 2024 saw three state elections in East Germany.

## Method

### State Assignment

To classify whether an article is about an East or West German state, both editor tags and article leads (topline, title and first sentence) were used. An article is East (West) if all states named in the two are East (West) states, with at most three states. A gazetteer was created with the help of an LLM to list state names, their genitives, adjectives, demonyms and cities within a state that have a population of more than 100,000 as of 31 December 2023 (Statistisches Bundesamt, 2024) plus Schwerin[^2] mapped to the respective state they’re in. Further, context-only forms are written for the cities “Halle, Essen, Münster, Siegen, Hagen”, as they all have additional meanings in the German language. The city of “Karlsruhe” is excluded in the city to state mapping as this is where the federal court lies. An article mentioning Karlsruhe therefore often refers to federal court decisions. Berlin has been assigned as neutral and Berlin-only articles have thus been excluded[^3].

Of the 140 unique editor tags, 125 mapped to a state. Together with the lead-based assignment, 1,697 of 18,665 articles were assigned with a state. 563 articles were tagged as reporting on exclusively East German states, 1,134 on exclusively West German states. To validate state assignment, 150 articles were checked by a human to see if an article is really about the assigned state.

**Table 1.** Precision of the East/West state assignment in the hand-checked sample of 150 articles, overall, by assignment source and by group.

| | correct / checked | precision | 95% CI (Wilson) |
|---|---|---|---|
| all | 115 / 150 | 76.7% | 69–83% |
| both tags and lead | 46 / 50 | 92% | 81–97% |
| lead only | 34 / 50 | 68% | 54–79% |
| tags only | 35 / 50 | 70% | 56–81% |
| East | 41 / 52 | 79% | 66–88% |
| West | 74 / 98 | 76% | 66–83% |

### Pre-processing and Embeddings

To prepare the articles’ text for embedding, the variables topline, title, teaser and article text are joined with “.” For all 18,665 articles, every gazetteer term was masked as well as regional collective labels[^4] and regional broadcaster names to ensure topics in the topic modelling do not form around regions but subjects. The model used for the embeddings was mixedbread-ai/deepset-mxbai-embed-de-large-v1, which has a maximum sequence length of 512. Embeddings were run on MacBook GPU with a batch size of 16 which took 47 minutes.

After the embeddings were done it was found that 90.5% of the texts in the corpus exceed the 512-token limit, meaning the embeddings rest on 39.1% of all tokens. However, as news articles follow an inverted pyramid in their narration, meaning important information is placed within the first paragraphs of the article, no further chunking was performed.

### Topic Modelling

For the topic modelling, BERTopic was fitted on one document per topic and run. Several models were run on different minimum topic sizes to decide on a choice of K. The choice of K was evaluated based on the NPMI coherence score and OCTIS topic diversity plus a final step of human judgement.

The default BERTopic topic size of 10 produced the second highest coherence score, however the min_topic_size of 25 resulted in the highest coherence score alongside a significant increase in diversity, with a jump from 0.78 to 0.86. The coherence was additionally validated by a human coder judging all final topics as interpretable in the labelling process.

**Table 2.** Topic model comparison: number of topics (K), share of outliers, NPMI coherence and topic diversity. The chosen model is in bold; values are before merging.

| model | min_topic_size | K | outliers | NPMI | diversity |
|---|---|---|---|---|---|
| BERTopic | 10 (default) | 376 | 24.0% | 0.209 | 0.78 |
| **BERTopic (chosen)** | **25** | **160** | **26.5%** | **0.218** | **0.86** |
| BERTopic | 50 | 84 | 30.2% | 0.207 | 0.90 |
| BERTopic | 100 | 31 | 34.5% | 0.111 | 0.98 |
| LDA | – | 160 | – | 0.039 | 0.87 |

A comparison of the corpus using an LDA baseline revealed significantly lower coherence. Looking closely at the top words for every topic, this lower coherence is most likely explained by the combination of words like the following:

> “satelliten, ariane, starlink, ups, tech, weltraumbahnhof, birkenstock, rakete, trägerrakete, kourou”

Although most of them refer to the theme of space, the German shoe brand “Birkenstock” was joined into the topic as well.

Looking deeper into the topics produced by the BERTopic model also revealed a series of near-duplicates, which were merged following a human evaluation of a heatmap. Because the topic embeddings were very similar, the word view option was used and the decisions were based on the 40 most similar pairs. The merging process reduced the number of topics from 160 to 144, decreased coherence to 0.215 but increased diversity to 0.88.

After merging topics, 4,942 articles remained as outliers. To not risk the further reduction of data, the outliers were reassigned with BERTopic with the c-tf-idf strategy. An outlier was reassigned only if its similarity to its best topic reached the 10th percentile of the similarities between already assigned articles and their topics (0.119). This successfully reassigned 2,267 articles and reduced the share of outliers to 14.3%.

### Labelling

The 144 topics produced by the BERTopic model were hand-labelled by a human presented with the topic size, the top 10 words and the openings (300 characters) of three representative articles. Alongside a representative label, the human coder also assigned one of the 14 categories for H1 as set in the h1_codebook.md.

![](../results/figures/fig1_intertopic_map.png)

**Figure 1.** Intertopic distance map of the 144 final topics. Each circle is a topic, its size shows the number of articles and circles close together have similar content. Colours show whether a topic belongs to the H1 categories expected more often in the East (blue), those expected less often (orange) or the exploratory categories (grey). The ten largest topics are labelled.

For H2, the full unmasked texts were searched for containing the collective labels “ostdeutsch\*”, “Osten/Ostens” in East articles (as per state assignment) and “westdeutsch\*”, “Westen/Westens” in West articles (as per state assignment). The known terms “Nahe(n)/Mittlere(n)/Ferne(n) Osten” and “Westdeutscher Rundfunk” were masked because they refer to neither field of interest. Groups with up to 100 matching articles were to be checked in full, and larger groups through a random sample of 100. Accordingly, all 61 West articles and a random sample of 100 of the 135 East articles were checked. The number of East articles with a confirmed label was then estimated from the precision found in the sample.

## Validation and Interpretation

### H1

H1 asked whether Tagesschau covers East German states through different topics than West German states. It was predicted that topics in East German states were more focused on politics, extremism and protest and less in economy, culture and science. A few more categories were added in the labelling process (notably before seeing East/West tags) as exploratory categories[^5]. To test H1, 471 articles about the East were compared with 939 articles about the West, each sorted into **one** of the mentioned 14 categories. Overall, the results support H1. 67.5% of the East German articles are either concerned with politics, extremism or protest, whilst the same three topics make up only 39.7% of the West German articles. Further, the combination of economy, culture and science only made up 11.3% in East German articles whilst West German articles saw a slightly higher reporting of these topics with 18.6%. Generally it can also be said that coverage on East Germany itself is much smaller when compared to West Germany, with almost every exploratory category for H1 having fewer articles.

![](../results/figures/fig2_h1_differences.png)

**Figure 2.** Difference between the East and West share of each topic category in percentage points. Bars to the right show categories more common in East articles, bars to the left those more common in West articles. The gap in politics is by far the largest.

However, as Figure 2 also reveals, H1 is supported almost entirely through politics. This can be traced back to the 2024 state elections that took place in Saxony, Thuringia and Brandenburg. A robustness check was therefore done on 2023 only, to see whether the drastic effect applies outside of election periods.

**Table 3.** Robustness checks for H1, East vs. West. P + E + P = politics, extremism and protest; E + C + S = economy, culture and science. The East / West column gives the number of articles.

| check | East / West | P + E + P | E + C + S |
|---|---|---|---|
| single-state only | 412 / 852 | 64.3% vs. 40.5%, p < 0.001 | 12.9% vs. 19.8%, p = 0.003 |
| outliers left out | 379 / 780 | 65.7% vs. 36.5%, p < 0.001 | 12.1% vs. 19.9%, p = 0.001 |
| **2023 alone** | **98 / 375** | **50.0% vs. 42.4%, p = 0.22** | **18.4% vs. 22.1%, p = 0.50** |

Whilst the robustness check also shows a disparity between the coverage of politics, extremism and protest between the East (50%) and the West (42.4%), it is much smaller and less drastic than when including the election year 2024. For 2023 alone, neither the difference in politics, extremism and protest (p = 0.22) nor the difference in economy, culture and science (p = 0.50) is statistically significant, although the small number of East articles in that year (98) also makes a difference harder to detect.

### H2

To confirm that East German states are more often described as a bloc, articles were searched for collective labels with a sample being validated by a human coder. Through the coding process itself it was already found that the search for collective labels was more accurate (87%) amongst East matching articles, whilst the West labels in articles were much more ambiguous, often referring to the geopolitical West, rather than the West of Germany.

![](../results/figures/fig3_h2_labels.png)

**Figure 3.** Share of East and West articles with at least one confirmed collective label for their own group. The East share is at least four times the West share in all three checks, including 2023, a year without East state elections. All three differences are statistically significant (chi-square tests, p < 0.001); East counts are estimated from the hand-checked sample.

Unlike H1, H2 is clearly supported and also holds in 2023, a year without East state elections. Even at the lower end of the East precision interval (79%), the East share would be about 19%, still about six times the West share. Multi-state East articles use the label more (20.8% overall vs. 16.9% single-state), consistent with the East being written about as a bloc.

### Exploratory

After the confirmatory findings for H2, an exploratory analysis was made to look at the topics of articles that use the collective terms “ostdeutsch\*” and “westdeutsch\*”[^6].

**Table 4.** Topic categories of articles using “ostdeutsch\*” only (418 articles, 364 with a category), “westdeutsch\*” only (89, 80 with a category) or both (134, 98 with a category), compared with all articles. Percentages refer to articles with a category; five of the 14 categories are shown.

| category | ostdeutsch\* only | westdeutsch\* only | both | all articles |
|---|---|---|---|---|
| Politics | 45.1% | 28.7% | 29.6% | 14.0% |
| Social policy | 10.2% | 20.0% | 31.6% | 10.1% |
| Culture | 3.8% | 6.2% | 10.2% | 2.0% |
| Economy | 12.6% | 15.0% | 14.3% | 15.8% |
| Foreign affairs | 3.0% | 11.2% | 2.0% | 16.5% |

Table 4 reveals 134 of the 223 articles using “westdeutsch\*” also use “ostdeutsch\*”, which points to a direct comparison being made within the article. However, only 24% of the 552 “ostdeutsch\*” articles also use “westdeutsch\*”. “Westdeutsch” therefore mostly appears as the comparison point for East, supporting H2.

## Limitations

When initially choosing the *Awesome Tagesschau* dataset it was not clear to what extent the data is complete. Only after the data processing it was found that a lot of the articles lacked a ressort (desk) tag, which left some articles concerned with foreign affairs in the final dataset.

The data preparation and the state assignment also significantly reduced the size of the dataset used for the final analysis. Only after starting the project however it was found that the Tagesschau API is actually accessible for all, with a limitation of 60 requests per hour. Unfortunately, this limit on calls would have also resulted in not enough data points. A future retrial of the experiment however could find significant success with increasing the amount of data available for analysis and not limit it to three years in which one was a significant election year in East Germany.

Further, a lot of human coding and evaluation was performed throughout this experiment pipeline. To ensure the decisions of one human coder are correct, a future experiment should include a second coder to measure the agreement between the two.

## Conclusion

This paper asked whether Tagesschau covers East German states through different topics and collective labels than West German states. For the period from January 2023 to May 2025, the answer is yes, but the two hypotheses are not supported equally well.

H1 is supported for the full period, as articles about East German states are more concentrated in politics, extremism and protest and less in economy, culture and science. However, this result rests almost entirely on politics and is not statistically significant in 2023 alone. The different topic agenda may therefore largely reflect the state elections of 2024 rather than a lasting pattern in the coverage. The strong link between East Germany and right-wing ideology found by the MDR study (Kopplin and Jacobs, 2025) is also only weakly mirrored here, with extremism being just 3.3 points higher in East articles.

H2 is supported more clearly. East articles use a collective label about six and a half times as often as West articles, and this difference also holds in 2023. “Westdeutsch\*” on the other hand mostly appears alongside “ostdeutsch\*”. This suggests that East Germany is regularly named as a region of its own, whilst West Germany is rarely named at all and is mostly mentioned as a point of comparison.

The clearest difference is thus not what Tagesschau reports on, but how it names the East. Whether this naming contributes to the continued feeling of difference amongst East Germans cannot be answered with this data. Future research could test this with more years of coverage, further news outlets and a second human coder.

## References:

Bertelsmann Stiftung (2020) *Studie - 30 Jahre danach: Ost und West uneins über Deutsche Einheit*. Available at: <https://www.bertelsmann-stiftung.de/en/themen/aktuelle-meldungen/2020/september/30-jahre-danach-ost-und-west-uneins-ueber-deutsche-einheit> (Accessed: 22 December 2026).

Hans Böckler Stiftung (2024) *Die ökonomische und soziale Situation Ostdeutschlands*. Available at: <https://www.boeckler.de/de/auf-einen-blick-17945-die-okonomische-und-soziale-situation-ostdeutschlands-17949.htm> (Accessed: 22 December 2026).

Kopplin, M. and Jacobs, O. (2025) *‘ES IST KOMPLIZIERT... Der Osten in den Medien’*. Available at: <https://www.mdr.de/nachrichten/deutschland/gesellschaft/dossier-ostdeutschland-in-den-medien-100.pdf> (Accessed: 22 December 2026).

Statistisches Bundesamt (2024) *Städte nach Fläche, Bevölkerung und Bevölkerungsdichte am 31.12.2023*. Available at: <https://www.destatis.de/DE/Themen/Laender-Regionen/Regionales/Gemeindeverzeichnis/Administrativ/Archiv/Standardtabellen/05_StaedteVorjahr.html> (Accessed: 23 December 2026).

Statistisches Bundesamt (2025) *35 Jahre Deutsche Einheit: Bevölkerung seit 1990 um 3,8 Millionen Menschen gewachsen*. Available at: <https://www.destatis.de/DE/Presse/Pressemitteilungen/2025/08/PD25_N047_12.html> (Accessed: 22 December 2026).

*stefan-it/awesome-tagesschau · Datasets at Hugging Face* (2025). Available at: <https://huggingface.co/datasets/stefan-it/awesome-tagesschau> (Accessed: 22 December 2026).

[^1]: ‘New States’ or in German, ‘Neue Bundesländer’ is a collective term for the federal states that joined the West German Federal Republic after reunification in 1990. They include: East Berlin, Brandenburg, Mecklenburg-Vorpommern (Mecklenburg-Western Pomerania), Sachsen (Saxony), Sachsen-Anhalt (Saxony-Anhalt) and Thüringen (Thuringia).

[^2]: Schwerin is the state capital of Mecklenburg-Vorpommern, with a population of less than 100,000.

[^3]: Berlin is both the political and the national capital of Germany.

[^4]: ostdeutsch\*, westdeutsch\*, mitteldeutsch\*, norddeutsch\*, süddeutsch\*, Osten/Ostens, Westen/Westens, Ossi(s)/Wessi(s), neue/alte (Bundes)länder, Ostländer, Ostbeauftragte, Ost-West-…/West-Ost-…

[^5]: Exploratory categories were: Finance, Social Policy, Migration, Climate, Foreign Affairs, Health Policy, Justice and Other

[^6]: Two rather than the previous four terms were used deliberately, as no human validation was done for the exploratory analysis.
