# Trump's Social Media Posts and Bitcoin Returns: A Large Language Model Analysis

Master's thesis, National Chengchi University (NCCU), Taiwan, 2025.

**Title (EN):** The Study of the Relationship Between Trump's Social Media Posts and Bitcoin Returns During the 2024 U.S. Presidential Election with A Large Language Model Analysis
**Title (ZH):** 基於大型語言模型分析2024年美國總統大選期間川普社群媒體發文與比特幣關係研究

| | |
|---|---|
| Author | Ignatius Harry Cahiadharma (柯昱安) |
| Degree | M.A., International Master's Program of Applied Economics and Social Development (IMES), College of Social Sciences |
| Advisors | Pien, Chung-Pei (卞中佩); Kendro Vincent (羅秉政) |
| Committee | Wu, Wen-Chieh (吳文傑); Chen, Fang-Yu (陳方隅); Cheng, Hsu-Kao (鄭旭高) |
| Year | 2025 (academic year 113), 69 pages, English |

## Read the paper

- Full text and metadata (NCCU Thesis System): <https://thesis.lib.nccu.edu.tw/detail/ea105ef0b7e1d63fbdfebb63f4950617/?seq=1&goto=1>
- NCCU Academic Hub record: <https://nccur.lib.nccu.edu.tw/handle/140.119/158548>
- Defense slides (39 pages): [`slides/Thesis-Defense-Slides.pdf`](slides/Thesis-Defense-Slides.pdf)

## Abstract

Given the heightened economic uncertainty during the 2024 U.S. presidential election and Donald Trump's active promotion of cryptocurrency narratives on Truth Social, it is essential to examine how his digital communication influences investor perception and Bitcoin returns. While prior studies have typically relied on traditional sentiment analysis tools that struggle to capture the emotional and rhetorical complexity of political language, this study addresses that gap by analyzing Trump's posting behavior, key topics, and sentiment. It specifically investigates whether optimism, especially when combined with crypto-related narratives, affects Bitcoin returns.

Utilizing Natural Language Processing (NLP) on more than 4,000 unstructured posts, the study compares the performance of traditional sentiment models such as VADER with transformer-based large language models like GPT-3o and GPT-4o, while also assessing the moderating role of crypto narratives. Drawing from 4,131 Truth Social posts made by Trump during the election period, the content is aggregated into 170 daily sentiment observations and linked to daily Bitcoin returns using OLS regression with Newey-West standard errors. Sentiments are classified as positive, negative, or neutral using GPT-4o, the model with the highest classification accuracy, with additional controls for macroeconomic factors, internal Bitcoin indicators, and Trump's favorability rating.

The analysis reveals consistent posting patterns, with Trump frequently employing populist rhetoric, anti-elite framing, and appeals to "the people." Although his posts were often negatively charged, average and positive sentiments, particularly those referencing cryptocurrency, were significantly associated with increases in Bitcoin returns. Posts that engaged audiences most were typically made during U.S. evening hours. GPT-4o outperformed other models in detecting nuanced populist sentiment, demonstrating its strength over both GPT-3o and VADER. This study introduces a novel moderation framework to explore how crypto-related narratives amplify the effects of Trump's sentiment on financial markets.

## Keywords

Sentiment Analysis, Natural Language Processing (NLP), Large Language Models (LLMs), Truth Social, Bitcoin Returns, Political Communication, Cryptocurrency Narratives, Time Series Analysis, OLS Regression, Python, R

## Method at a glance

| Step | Detail |
|---|---|
| Data | 4,131 Truth Social posts during the 2024 election period, aggregated to 170 daily observations |
| Sentiment models | VADER vs. GPT-3o vs. GPT-4o (GPT-4o had the best classification accuracy) |
| Outcome | Daily Bitcoin returns |
| Estimation | OLS with Newey-West robust standard errors |
| Controls | Macroeconomic variables, internal Bitcoin indicators, Trump's favorability rating |
| Moderator | Crypto-related narrative |

## Cite

> Cahiadharma, I. H. (2025). *The Study of the Relationship Between Trump's Social Media Posts and Bitcoin Returns During the 2024 U.S. Presidential Election with A Large Language Model Analysis* [Master's thesis, National Chengchi University].

## Author

Ignatius Harry · <https://ignatiusharry.my.id> · [GitHub](https://github.com/IgnatiusHarry)
