# Global Prosperity Clustering
K-means segmentation of 167 countries using 12 prosperity indicators (R)

> GDP 하나로는 설명되지 않는 국가 발전 구조를, 12개 다차원 지표와 K-means 군집 분석으로 세 그룹으로 나눔. 분류 결과를 실제 지역별 발전 지형과 대조해 타당성 확인.

| | |
|---|---|
| **Question** | Can countries be segmented into meaningful development groups using multidimensional indicators rather than a single metric like GDP? |
| **Data** | 2023 Global Country Development & Prosperity Index (Legatum Institute) — 167 countries × 12 indicators |
| **Methods** | EDA, normalization, K-means clustering, Elbow method (WCSS), centroid comparison, choropleth mapping |
| **Tools** | R (`stats::kmeans`, `GGally`, `ggplot2`, `rnaturalearth`, `knitr`) |
| **My role** | Course project (Applied Regression Methods, Mount Holyoke College). Carried out the full analysis — data preparation, clustering, visualization, and interpretation |
| **Result** | Three clusters (Advanced / Transitional / Structurally Constrained), separated mainly by Governance and EconomicQuality, consistent with real-world regional patterns |

The same approach applies to customer segmentation, market grouping, and risk classification.
같은 방법론은 고객 세분화, 시장 그룹화, 리스크 분류에도 쓰입니다.

---

## Key Findings | 주요 결과
- **K = 3** selected with the Elbow method (WCSS inflection point). 엘보우 기법으로 군집 수 K = 3 결정
- Three groups: **Structurally Advanced / Transitional / Structurally Constrained**
- **Governance and EconomicQuality** showed the largest centroid differences between clusters. 거버넌스와 경제 품질이 군집을 가르는 핵심 변수
- Cluster assignments **matched real-world development geography** (North America & Western Europe vs Eastern Europe & Latin America vs Sub-Saharan Africa). 실제 지역별 발전 지형과 대조해 타당성 확인
- Prosperity is not explained by economic metrics alone — governance, social capital, and institutional stability move together.

## Cluster Summary

| Cluster | Characteristics | Geography |
|---|---|---|
| **1 · Structurally Advanced** | High governance, safety, and economic quality; low internal variance | North America, Western Europe, Oceania |
| **2 · Transitional / Emerging** | Moderate scores across most indicators; uneven growth | Latin America, Eastern Europe, parts of Asia |
| **3 · Structurally Constrained** | Low governance and economic quality; higher internal variance | Sub-Saharan Africa, parts of South Asia |

---

## Data
**Source:** [2023 Global Country Development & Prosperity Index (Legatum Institute)](https://index.prosperity.com/rankings) — cross-country indicators across economic, institutional, and social dimensions

| Variable | Description |
|---|---|
| `SafetySecurity` | Freedom from conflict, terrorism, and crime |
| `PersonalFreedom` | Rights to speech, assembly, and individual autonomy |
| `Governance` | Democracy, rule of law, government effectiveness |
| `SocialCapital` | Personal relationships and civic engagement |
| `InvestmentEnvironment` | Conditions for private investment and credit access |
| `EnterpriseConditions` | Business environment and market competition |
| `MarketAccessInfrastructure` | Ease of trade and infrastructure quality |
| `EconomicQuality` | Macroeconomic stability and employment quality |
| `LivingConditions` | Standard of living and access to basic services |
| `Health` | Population health and healthcare access |
| `Education` | Quality and accessibility of education |
| `NaturalEnvironment` | Environmental quality and sustainability |

`AverageScore` was excluded because it is a composite of the 12 indicators. 합성 지표라 중복 정보로 제외

---

## Analysis

### Step 1. Exploratory Data Analysis
1. Distributions (histogram, density)
   ![Histogram](Graphs/histogram.png)
   ![Density](Graphs/density%20plot.png)
2. Outliers (boxplot)
   ![Boxplot](Graphs/box%20plot.png)
3. Pairwise relationships and correlation
   ![GGpairs](Graphs/ggpairs.png)
   ![Correlation matrix](Graphs/correlation%20matrix.png)

Economic and governance indicators were strongly correlated with each other; NaturalEnvironment and PersonalFreedom were weaker, suggesting they may differentiate countries in other ways.

### Step 2. Normalization | 정규화
K-means uses Euclidean distance, so all variables were normalized. Without this, variables with larger ranges (e.g., EconomicQuality) would dominate the distance calculation.

![Normalization](Graphs/normalization.png)

### Step 3. Choosing K
Total within-cluster sum of squares (WCSS) drops sharply up to **K = 3** and then levels off — more clusters add little explained variance.

![Elbow method](Graphs/elbow%20method.png)

---

## Results

![Clustered pairs](Graphs/ggpairs%20clustered.png)
![Cluster plot](Graphs/clusterplot.png)

**Cluster 1 — Structurally Advanced:** high Governance, SafetySecurity, EconomicQuality, InvestmentEnvironment, Education, and Health; homogeneous performance.

**Cluster 2 — Transitional / Emerging:** moderate scores across most indicators; development momentum without the institutional depth of Cluster 1.

**Cluster 3 — Structurally Constrained:** low Governance, EconomicQuality, SafetySecurity, and LivingConditions; more heterogeneity within the cluster.

### Geographic Check | 지리적 분포 대조

![Choropleth map](Graphs/choropleth%20map.png)

The segmentation lines up with global development geography, supporting the validity of the clusters.

## Analytical Insights
1. **Prosperity is institutional, not just economic.** Cluster 1 leads in governance, social capital, and education as well as economics.
2. **Governance, EconomicQuality, and LivingConditions** showed the largest centroid gaps.
3. **Multidimensional segmentation** can support aid targeting, investment risk grouping, and policy benchmarking better than a GDP ranking alone.

Output metrics reviewed: cluster size, within-cluster sum of squares, between-cluster variance, centroids.

## Limitations & Next Steps | 한계 및 개선 방향
- K-means assumes spherical clusters and is sensitive to initialization
- Silhouette score not yet computed — would add a quantitative check on cluster quality
- PCA visualization and comparison with hierarchical clustering or GMM are possible next steps

## References
- Xie, Y. (2024). *knitr: A General-Purpose Package for Dynamic Report Generation in R* (v1.49). CRAN. https://cran.r-project.org/web/packages/knitr/index.html
- Massicotte, P. (2023). *rnaturalearth: World Map Data from Natural Earth* (v1.0.1). CRAN. https://cran.r-project.org/web/packages/rnaturalearth/index.html
- Xvivancos. (2024). *Tutorial: Clustering wines with K-means*. Kaggle. https://www.kaggle.com/code/xvivancos/tutorial-clustering-wines-with-k-means/report
- James, G., Witten, D., Hastie, T., & Tibshirani, R. (2021). *An Introduction to Statistical Learning with Applications in R* (2nd ed., pp. 515–519). Springer.
- Eric J. *K-Means Clustering: 7 Pros and Cons Uncovered*. Datarundown. https://datarundown.com/k-means-clustering-pros-cons/
- Juliana D. (2021). *Supervised versus unsupervised learning: What's the difference?* IBM. https://www.ibm.com/think/topics/supervised-vs-unsupervised-learning
- parvezcs20. (2023). *Demonstration of K-Means Assumptions*. GeeksforGeeks. https://www.geeksforgeeks.org/demonstration-of-k-means-assumptions/
