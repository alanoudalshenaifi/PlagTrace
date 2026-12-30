# 🔍 PlagTrace – Plagiarism Detection System
An AI course project (CS 370T) that compares two English texts and reports a similarity score and risk level using a Genetic Algorithm.

## Links
- 🌐 [Live demo](https://plagiarismdemo.netlify.app)
- 💻 [Run in Google Colab](https://colab.research.google.com/drive/1smWT--ep5RG-wCDVpLNsmjrpkKFWTkw4?usp=sharing)
- 📊 [Presentation](Plagiarism_Detection_Infinitum.pdf)
- 🖼️ [Poster](Poster.pdf)

> Note: the poster shows the web demo settings (10 individuals, 20 generations). The notebook uses 20 individuals and 300 generations.

## How It Works
1. **Preprocessing:** lowercasing, punctuation and stop-word removal, stemming (NLTK)
2. **Chromosome:** one bit per unique word (selected or not)
3. **Fitness:** common selected words ÷ total unique words
4. **Evolution:** selection with elitism, single-point crossover, mutation (20 individuals, 300 generations)
5. **Output:** High (≥70%), Moderate (40–69%) or Low (<40%)

## Results
- The GA reached the exact Jaccard similarity in 198 of 200 test runs.
- 4 of 6 test cases gave the expected risk level.

## Limitations
Detects matching words only (not synonyms), ignores word order, and supports English only.

## My Contribution
Text preprocessing and problem formulation.

## Team
Group project (5 students).
