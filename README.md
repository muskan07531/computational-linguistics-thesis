# Evaluating LLaMA 3.3 on Monolingual and Code-Switched Sindhi–English Inputs: A Bidirectional Matrix Language Analysis

## About This Project

This project investigates how LLaMA 3.3 (70B) handles monolingual and code-switched language varieties. I created four custom multiple-choice question (MCQ) datasets, each containing 100 questions with four options (one correct answer and three distractors).

All answer options were kept in English across all four conditions. This decision was made because the Matrix Language Frame (MLF) model cannot be meaningfully applied to single-word options. Keeping the options consistent in English also helped avoid confounding variables across conditions.

The monolingual English dataset served as the baseline for evaluating the model's performance. I first compared its performance on monolingual Sindhi against this baseline to examine the performance gap between the two languages. The two code-switched datasets were then used to examine whether combining English and Sindhi in different matrix-language configurations could improve performance.

Each dataset was fed to LLaMA 3.3 (70B) using zero-shot prompting, with the model instructed to select one answer per question. Responses were scored using a binary system (1 for correct, 0 for incorrect), and performance was measured using accuracy across all four dataset conditions.

## Datasets

I created four original datasets, each containing 100 MCQs.

| Dataset | Description |
|---|---|
| Monolingual English | English questions |
| Monolingual Sindhi | Sindhi questions |
| English Matrix + Sindhi Embedded Language | English grammatical frame with Sindhi lexical items |
| Sindhi Matrix + English Embedded Language | Sindhi grammatical frame with English lexical items |

All four datasets contain the same number of questions and use English answer options.
### Question Domains

The questions in the datasets cover three domains: geography, culture, and history. The distribution is as follows:

| Domain | Number of Questions |
|---|---:|
| Geography | 41 |
| Culture | 30 |
| History | 29 |
| **Total** | **100** |

## Experimental Design

The experiment was based on the Matrix Language Frame (MLF) model proposed by Myers-Scotton (1993). Under this model, the matrix language provides the grammatical structure of a code-switched utterance, while the embedded language supplies lexical items.

I used two code-switched configurations to examine whether the direction of code-switching made a difference in the model's performance:

- **English Matrix + Sindhi Embedded Language:** English provided the grammatical frame, with Sindhi lexical items inserted into it.
- **Sindhi Matrix + English Embedded Language:** Sindhi provided the grammatical frame, with English lexical items inserted into it.

The two configurations were compared with the monolingual conditions, with monolingual English serving as the baseline.

## Methodology

- **Model tested:** LLaMA 3.3 (70B), accessed through the Groq API.
- **Dataset size:** 400 MCQs across four conditions (100 questions per condition).
- **Prompting strategy:** Zero-shot prompting.
- **Scoring:** Binary scoring (1 = correct, 0 = incorrect).
- **Evaluation metric:** Accuracy.
- **Statistical tests:** Cochran's Q test and McNemar's test.
- **Theoretical framework:** Matrix Language Frame (MLF) model.

## Key Findings

The model's accuracy across the four conditions was as follows:

| Dataset | Accuracy |
|---|---:|
| Monolingual English (Baseline) | 65% |
| Sindhi Matrix + English Embedded Language | 65% |
| English Matrix + Sindhi Embedded Language | 63% |
| Monolingual Sindhi | 60% |

Accuracy varied across conditions; however, the differences were not statistically significant. The observed results show slightly higher accuracy in the English-dominant conditions than in monolingual Sindhi. The Sindhi Matrix + English Embedded Language condition achieved the same accuracy as the English baseline. These findings offer preliminary insights into how different language configurations may affect LLaMA 3.3's performance on Sindhi inputs.

## Limitations and Future Work

This study uses a relatively small dataset of 100 questions per condition and evaluates only one model, LLaMA 3.3 (70B). Therefore, the findings are preliminary and cannot be generalized to other models or low-resource languages.

I am currently expanding the dataset to 2,000 questions to examine whether similar patterns hold with a larger sample. Future work will also include testing other models and incorporating qualitative analysis to better understand the differences in performance across language configurations.

## Repository Structure

- **data/** — Contains the four MCQ datasets used in the experiment.
- **code/** — Contains the code used to run the experiment and evaluate model responses.

## Reproducing the Experiment

The datasets are available in the `data/` folder, and the code for running the experiment is available in the `code/` folder.

The experiment uses the Groq API to access LLaMA 3.3 (70B). An API key is required to run the model evaluation.

## Author

**Muskan**  
Linguistics Major, Bahria University, Karachi
