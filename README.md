# 2023 Global Development & Prosperity
Unsupervised Learning Analysis of National Prosperity Patterns using K-Means (R)

## Project Objective
Traditional country comparisons often rely on a single metric such as GDP.

However, national prosperity is multidimensional — shaped not only by economic performance, but also by governance, social capital, health, education, and institutional quality.

This project aims to answer:

**Can countries be structurally segmented into meaningful development groups using multidimensional prosperity indicators?**

Rather than ranking countries, this analysis focuses on identifying latent structural patterns using unsupervised learning.

## Datasets

Source: __2023 Global Country Development & Prosperity Index__ (167 countries, 12 indicators)

https://index.prosperity.com/rankings

The dataset includes cross-country macro-level indicators across economic, institutional, and social dimensions.

Variable Used:
- `SafetySecurity`: Freedom from conflict, terrorism, and crime
- `PersonelFreedom`: Right to speech, assembly, and individual autonomy
- `Governance`: Quality of democracy, rule of law, and government eﬀectiveness
- `SocialCapital`: Strength of personal relationships and civic engagement
- `InvestmentEnvironment`: Conditions for private investment and credit access
- `EnterpriseConditions`: Business environment and market competition
- `MarketAccessInfrastructure`: Ease of trade and quality of infrastructure
- `EconomicQuality`: Macroeconomic stability and employment quality
- `LivingConditions`: Standard of living and access to basic services.
- `Health`: Population health and healthcare access.
- `Education`: Quality and accessibility of education.
- `NaturalEnvironment`: Environmental quality and sustainability.

`AverageScore` was excluded to avoid redundancy since it represents a composite of all indicators.

## Analytical Framework

### Step 1. Exploratory Data Analysis (EDA)

Before clustering, I conducted a full structural exploration:

1. Distribution analysis (Histogram, Density plots)
    ![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/histogram.png)
    ![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/density%20plot.png)
2. Outlier detection (Boxplots)
    ![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/box%20plot.png)
3. Pairwise relationships (GGpairs)
    ![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/ggpairs.png)
4. Correlation matrix
    ![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/correlation%20matrix.png)

**Key finding**:

Most economic and governance-related indicators show strong positive correlations, suggesting underlying structural cohesion among high-performing countries.
NaturalEnvironment and PersonalFreedom exhibited weaker correlations, indicating potential differentiating effects.

### Step 2. Data Preprocessing
Since K-means relies on Euclidean distance, all variables were normalized to ensure scale consistency.
![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/normalization.png)

Without normalization, variables with larger ranges (e.g., EconomicQuality) would dominate distance calculations.

### Step 3. Determining Optimal K

The Elbow Method was used to evaluate within-cluster sum of squares (WCSS).

- The number of clusters, K, is chosen at the point where the gain will drop giving an angle in the graph. As k increases, W(within-cluster sum of squares) decreases. We look for the “elbow” point, which is the point where the rate of decrease in W starts to level off. Therefore, our optimal value for k is 3. The total within-cluster sum of squares drops sharply at this point and then begins to level off, suggesting that adding more clusters beyond this point does not significantly improve the variance explained.

![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/elbow%20method.png)

The curve showed a clear inflection at **K = 3**

This suggests that three clusters capture the primary structural segmentation of global prosperity without unnecessary complexity.

## Clustering Results

K-Means (K = 3) revealed three structurally distinct groups
![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/ggpairs%20clustered.png)

#### Cluster Plot
![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/clusterplot.png)

### Cluster 1: Structurally Advanced Economies

**Characteristics**:
- High Governance and SafetySecurity
- Strong EconomicQuality and InvestmentEnvironment
- High Education and Health
- Low intra-cluster variance (homogeneous performance)

Interpretation: These countries exhibit institutional stability, economic resilience, and strong social infrastructure. Prosperity appears systemically reinforced across dimensions.

### Cluster 2: Transitional/Emerging Economies

**Characteristics**:
- Moderate scores across most indicators
- Balanced institutional and economic structure
- Moderate internal variance

Interpretation: These nations demonstrate development momentum but lack institutional depth seen in Cluster 1. Growth appears uneven across structural dimensions.

### Cluster 3: Structurally Constrained Economies

**Characteristics**:
- Low Governance and EconomicQuality
- Lower SafetySecurity and LivingConditions
- Higher variability within cluster

Interpretation: Structural weaknesses in institutions and economic foundations limit prosperity. Performance gaps suggest heterogeneity even within underdeveloped systems.

## Geographic Pattern

Mapping cluster assignments revealed clear regional structures:

![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/choropleth%20map.png)

- North America, Western Europe, Oceania → Cluster 1
- Latin America, Eastern Europe, parts of Asia → Cluster 2
- Sub-Saharan Africa, parts of South Asia → Cluster 3

This confirms that multidimensional structural segmentation aligns strongly with global development geography.

## Key Analytical Insights

1. Prosperity is Institutional, Not Just Economic
    - Countries in Cluster 1 outperform not only economically but also in governance, social capital, and education.
    - Economic strength alone does not define structural advancement.
2. Governance and Economic Quality Are Core Separators
    - The largest centroid differences were observed in:
        - Governance
        - EconomicQuality
        - LivingConditions
    - These variables played a dominant role in cluster differentiation.
3. Structural Segmentation Can Support Policy Strategy
    - Cluster membership can serve as a structural classification tool for:
        - International development aid targeting
        - Investment risk segmentation
        - Policy benchmarking
    - Rather than relying solely on GDP ranking, multidimensional clustering provides a more systemic perspective.

## Technical Implementation
- `stats::kmeans`
- `GGally`
- `ggplot2`
- `rnaturalearth`
- `knitr`

Output metrics reviewed:
- Cluster size
- Within-cluster sum of squares
- Between-cluster variance
- Cluster centroids

## Limitations & Future Improvements
- K-Means assumes spherical clusters (Euclidean boundary)
- Sensitive to initialization
- Silhouette score not implemented (future improvement)
- PCA visualization could improve cluster separability analysis
- Alternative clustering (Hierarchical, GMM) comparison recommended

## Final Takeaway
This project shows that global prosperity is not a linear economic ranking but a multidimensional structural system.

Unsupervised clustering reveals natural development groupings grounded in governance, institutional quality, and social infrastructure — reinforcing that sustainable prosperity is systemic rather than purely economic.

## Reference
- Xie, Y. (2024, November 8). A general-purpose package for dynamic report generation in R [R package knitr version 1.49]. The Comprehensive R Archive Network. https://cran.r-project.org/web/packages/knitr/index.html 
- Massicotte, P. (2023, December 15). World map data from Natural Earth [R package rnaturalearth version 1.0.1]. The Comprehensive R Archive Network. https://cran.r-project.org/web/packages/rnaturalearth/index.html 
- Xvivancos. (2024, November 16). Tutorial: Clustering wines with K-means. Kaggle. https://www.kaggle.com/code/xvivancos/tutorial-clustering-wines-with-k-means/report 
James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). K-means Clustering. In An introduction to statistical learning : with applications in R (2nd ed., pp. 515–519). essay, Springer. Retrieved December 1, 2024,.
- Eric J. K-Means Clustering: 7 Pros and Cons Uncovered. Datarundown. https://datarundown.com/k-means-clustering-pros-cons/
- Juliana D. (2021, March 12). Supervised versus unsupervised learning: What's the difference?. IBM https://www.ibm.com/think/topics/supervised-vs-unsupervised-learning
- parvezcs20. (2023, Dec 09). Demonstration of K-Means Assumptions. Geeksforgeeks https://www.geeksforgeeks.org/demonstration-of-k-means-assumptions/
