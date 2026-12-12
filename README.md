

https://github.com/user-attachments/assets/efe02c3e-1f10-4db1-89b2-e593395330d6

# ASA-dataQuest-video-analiz# Population Growth, Migration and Ageing in 237 Countries (1950–2023)

**ASA International Data Quest 2026 · Türkiye — 1st place (master's level)**

What drives population growth, and what does migration really do? Using the UN World Population Prospects 2024, we studied 237 countries and areas over 1950–2023 with descriptive statistics, dimension reduction, regression and machine learning. We paid particular attention to a trap that is easy to miss: population growth is, by definition, natural change plus net migration.

▶️ **[Watch the presentation (4:50)](#presentation)** · 📄 **[Slides (PDF)](slides/ASA_DataQuest_2026_slides.pdf)**

---

## Key findings

1. **Eight demographic indicators move as one block.** Fertility, birth rate, natural change, infant and under-5 mortality, life expectancy (at birth and at 65) and median age are strongly correlated (mean |Spearman ρ| = 0.85). Net migration is a separate dimension (|ρ| ≤ 0.37). We combined the eight indicators into a **Demographic Transition Index** with PCA; the first component holds 81% of their variance.

   <img src="images/correlation_heatmap.png" alt="Spearman correlations between nine demographic indicators, 2023" width="480">

2. **The death-rate paradox.** Countries with longer life expectancy do not have lower crude death rates. Japan lives 23 years longer than Niger yet has a higher crude death rate (12.3‰ vs 8.9‰), because its population is much older. Life expectancy alone explains 0.4% of cross-country differences in death rates; adding median age raises this to 77%. Crude death rates must always be compared after accounting for age.

   <img src="images/death_rate_paradox.png" alt="Crude death rate against life expectancy, coloured by median age" width="480">

3. **Migration explains 42% of cross-country growth differences** (2000–2023), and 30% among countries with at least 1 million people. The share of large countries where migration outweighs natural change rose from 3% in the 1950s to 24% in the last decade, as natural change approaches zero.

4. **Past migration predicts later growth only through persistence.** The effect of migration ten years earlier disappears once current migration is added to the model: countries that attracted migrants tend to keep attracting them.

5. **Migration's effect on ageing flips at a median age of about 23 years.** Migrants are mostly working-age adults, older than the typical person in a young country and younger than in an old one. Below the tipping point migration speeds up ageing; above it, migration slows ageing (interaction p < 0.001).

   <img src="images/migration_ageing_tipping_point.png" alt="Effect of net migration on ageing by median age, with the 23-year tipping point" width="480">

6. **Structural variables explain about one third of growth differences; complex models add little.** Out of sample, fertility, median age, life expectancy at 65 and infant mortality reach R² of 0.32–0.34 across all countries and 0.38–0.53 among countries with ≥1M people. Random Forest and Gradient Boosting give no clear gain over linear regression. Adding net migration raises R² to 0.97, but only because of the accounting identity, so we do not report it as explanatory power.

   <img src="images/model_comparison.png" alt="Predictive power of linear regression, Random Forest and Gradient Boosting; effects of fertility and median age on growth" width="720">

7. **COVID-19 was broad but mostly temporary.** Life expectancy fell in 195 of 237 countries between 2019 and 2021, recovered by a median of 1.66 years by 2023, and 24 countries remained below their 2019 level.

## Data

- **Source:** United Nations, World Population Prospects 2024, Demographic Indicators (medium variant)
- **Coverage:** 237 countries and areas, 1950–2100, 35,787 country-year observations, 53 numerical and 2 categorical variables
- **Analysis period:** 1950–2023 estimates; 2024–2100 projections were not treated as observations
- **Cleaning:** regional aggregates removed to avoid double counting; small territories (e.g. Monaco, Vatican City) analysed separately

## Methods

| Question | Methods |
|---|---|
| How do the indicators relate? | Spearman correlations, PCA (Demographic Transition Index) |
| Why do death rates look paradoxical? | Multiple regression with median age as a control |
| How much does migration explain? | Variance decomposition, lagged regression models (current vs. ten-year-lagged net migration rate) |
| Does migration speed up or slow ageing? | Regression with a migration × median age interaction |
| What explains growth? | OLS, Random Forest, Gradient Boosting; time-split and country-grouped cross-validation; permutation importance |

**Tools:** Python (pandas, NumPy, SciPy, statsmodels, linearmodels, scikit-learn, matplotlib)

## Ethics

We followed the ASA Ethical Guidelines for Statistical Practice: no double counting of regional aggregates, R² reported without the accounting identity, no causal claims from observational data, and neutral framing of migration as a flow of people rather than a problem.

## Limitations

The data are modelled UN estimates, not direct measurements. Projections (2024–2100) are not observations, and small territories can distort cross-country results.

## Presentation

Our competition video (4:50), presented by Remzi Efe Açıkel:

<!-- VIDEO: drag and drop ASA_DataQuest_2026_presentation.mp4 here in the GitHub editor -->

## Team — CROB DATA

- Ayşegül Cemre Kocalar
- Burak Çetintaş
- Remzi Efe Açıkel
- Osman Uçar

## Acknowledgements

We thank the American Statistical Association for organising the 2026 Data Quest and providing the dataset and guide, Prof. Ceylan Yozgatlıgil for her guidance and support, and the UN Population Division for the World Population Prospects 2024 data.

## Repository structure

```
├── README.md
├── images/          # key figures used in this README
└── slides/
    └── ASA_DataQuest_2026_slides.pdf
```
