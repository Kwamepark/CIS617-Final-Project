# CIS617-Final project
The Yard Milkshake Bar

Business description

The project analyzes customer feedback about The Yard Milkshake Bar in Kansas City, Missouri. The business sells specialty milkshakes and desserts. The goal was to use customer-review text and numerical review data to understand customer satisfaction, identify recurring service issues, and recommend practical operational improvements.
Dataset
The primary dataset came from Google Maps reviews exported with the Apify Google Maps Reviews Scraper. The descriptive-analysis notebook documents a sample of 100 reviews, while the written-review analysis uses 86 reviews with text. The Google Maps listing was recorded as having a 3.4/5 rating and 279 reviews at the time of collection. The 100-review sample is not the full listing population, so results should be interpreted as sample findings rather than a census of every customer review.

The reviews contain numerical star ratings and written comments. The analysis uses review identifiers, dates, star ratings, and review text where available. The sentiment, summarization, and RAG sections operate on the written-review dataset.
Executive summary of the analysis
1. Data loading, cleaning, and descriptive statistics
The notebook loads the Apify export, checks the data structure, removes records without written feedback for text-based analysis, and calculates descriptive statistics. It also examines rating counts, review length, and review timing.

| Star rating | Reviews |

|---|---:|

| 1 star | 24 |

| 2 stars | 13 |

| 3 stars | 8 |

| 4 stars | 11 |

| 5 stars | 44 |

| **Total** | **100** |

Based on the rating groups used in the notebook, 37% of the sample is negative (1–2 stars), 8% is neutral (3 stars), and 55% is positive (4–5 stars). The sample average is 3.38 out of 5. This mix shows that many customers were satisfied, but a substantial minority reported poor experiences. For management, the negative reviews should be treated as a source of operational clues, not dismissed because the five-star group is the largest.

2. Exploratory customer-experience themes
The notebook uses transparent keyword matching to flag review mentions of common topics. The notebook generates a topic table and chart for six keyword groups: taste/product quality, waiting/service speed, price/value, staff/service, cleanliness/ambience, and portion/size. It reports both all written reviews and the 1–2-star subset. The exact counts are recalculated from the uploaded dataset when the notebook runs, so the live table in Colab should be treated as the authoritative result.

These are keyword-based mentions, not verified complaint counts. A review can mention more than one topic, and a keyword may appear in a positive or neutral context. The comparison with low-star reviews helps prioritize topics for further investigation, but managers should read the matching excerpts before deciding that a topic represents a complaint.

3. Named Entity Recognition (NER)
The selected complete NER submission uses spaCy's pretrained English model and business-specific entity rules, followed by manual review and corrections. It extracts entity mentions from the written reviews and records details such as review ID, date, star rating, entity text, category, character offsets, and excerpt. The notebook also visualizes recognized entities with spaCy displaCy and exports the corrected entity dataset as name_entities.csv.

The manual audit matters because general-purpose NER can misclassify menu items, business names, locations, or informal expressions in short customer reviews. The correction rules remove obvious false positives and improve business-specific labels. The resulting entity list can help the business monitor named products, people, competitors, and locations mentioned by customers. It should be treated as a manually reviewed extraction, not as a perfect or formally benchmarked model: no independently labeled gold-standard dataset was used to calculate precision or recall.

4. VADER sentiment analysis and its relationship to star ratings
The sentiment section applies NLTK's VADER lexicon to the 86 written reviews. It produces negative, neutral, positive, and compound sentiment scores, assigns sentiment labels using the notebook's thresholds, and compares those labels with the numerical star-rating groups.

This is an example of text analytics interacting with numerical/statistical analysis: VADER measures the tone of the written comment, while the star rating records the customer's numerical evaluation. Looking at both provides more context than either measure alone. For example, a low star rating paired with strongly negative text can help identify an especially dissatisfied experience; a mismatch can signal sarcasm, mixed feedback, or a rating that does not fully reflect the wording. In the saved notebook output, the mean VADER compound score is 0.267 and the median is 0.433. VADER labels 52 reviews positive (60.5%), 25 negative (29.1%), and 9 neutral (10.5%). The Spearman correlation between star ratings and compound sentiment is 0.733 (p = 9.809 × 10⁻¹⁶). The star-based and VADER categories agree for 64 of 86 reviews (74.4%) and disagree for 22. These results show a strong positive relationship in this sample, while also showing that the two measures are not interchangeable. They should be interpreted as agreement between two imperfect indicators, not as proof that one measure is correct.

5. Text summarization: TextRank and Pegasus
The Unit 6 section compares two approaches on selected high- and low-rated reviews. TextRank is extractive: it selects important sentences from the original review. Pegasus is abstractive: it generates a shorter version in new wording. The notebook includes the side-by-side examples and a word-count comparison.

The lab selects 20 reviews (10 high-rated and 10 low-rated when enough records are available), creates both summaries, compares average word counts, and displays the results side by side. The submitted notebook retains these examples and comparison cells. TextRank is useful when the business needs a concise summary that stays close to the customer's original wording. Pegasus can produce a more compact summary, but generated summaries should be checked against the source because abstractive models can omit important details or introduce unsupported wording. The report does not state fixed word-count results because the retained lab file does not contain a saved output for that comparison.

6. Retrieval-Augmented Generation (RAG)
The Unit 7 notebook builds a retrieval workflow using review embeddings and a language model. It demonstrates a baseline answer without the review data, phrase-similarity comparisons, retrieval of the closest reviews, answers grounded in retrieved reviews, citation checks, and manager-style questions. All demonstration and test cells remain in the submitted notebook, including experiments that illustrate the limits of the method.

The business value of RAG is that a manager can ask natural-language questions and inspect the retrieved customer comments that informed an answer. It can help explore qualitative questions such as what customers say about a particular dessert, staff member, or service experience. However, the notebook also demonstrates why RAG should not be used as the source of exact counts. Answers can change when the number of retrieved reviews changes, a retrieved review may not support the generated claim, and a small retrieved subset does not represent the whole dataset. Keyword counts and statistical analysis are more appropriate for measuring how often a topic appears. RAG is best used as an exploratory assistant, with citations checked against the original reviews.

7. What the combined methods show
The methods serve different purposes:
- Descriptive statistics show the distribution of star ratings and review characteristics.
- Keyword analysis highlights recurring themes for further investigation.
- NER identifies specific names, products, businesses, and places mentioned in the text.
- VADER estimates the tone of each written review and allows comparison with star ratings.
- TextRank and Pegasus make long comments easier to review.
- RAG supports natural-language exploration of selected comments, while its retrieval and citation limitations must be checked.

Together, numerical analysis helps quantify patterns, while text analytics explains what customers may be describing. Neither should be used alone to make operational decisions.

Operational recommendations
1. Measure and manage waiting time. Record actual order-to-pickup time by day and time period. Compare actual waits with the estimates given to customers, then adjust staffing and preparation workflows during busy periods.
2. Improve order communication and accuracy. Provide realistic wait estimates, communicate delays, and use a clear order-status process so customers are not left uncertain.
3. Review price transparency and perceived value. Make prices, add-ons, souvenir-container charges, and other potential extras clear before checkout. Monitor price/value comments alongside ratings.
4. Maintain product quality and consistency. Continue monitoring flavor, presentation, portion, and preparation consistency because product quality is a frequently mentioned theme.
5. Strengthen service consistency. Review low-rated comments for examples involving staff interactions, order handling, and customer recovery. Use them to guide coaching and service procedures.
6. Create a recurring feedback dashboard. Track average rating, share of 1–2-star reviews, review volume, common topic mentions, sentiment distribution, and operational measures such as median wait time, on-time pickup rate, and order corrections.
7. Use AI tools with human verification. Use summaries and RAG to help staff review feedback faster, but check generated summaries and every cited review before acting on an AI-generated claim.
8. 
Conclusion
The review sample shows a generally positive customer response, particularly around the dessert experience, but also a meaningful group of low ratings. Waiting/service speed and price/value appear as recurring themes in low-rated written feedback and deserve focused operational attention. The business should begin by measuring real wait times, improving customer communication, reviewing price transparency, and monitoring product and service consistency. It should then compare those operational measures with future review ratings and comments to determine whether changes improve the customer experience.

The analysis is limited by the sample size, the fact that only 86 of the 100 sampled reviews contained written feedback, keyword-based topic identification, and the known limitations of automated NLP and generative AI. The results are useful for identifying areas to investigate, but they do not replace direct operational measurement or ongoing customer feedback.
