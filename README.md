# 2023 Global Development & Prosperity
다차원 번영 지표 기반 국가 세분화 분석 | K-Means Clustering of National Prosperity Patterns (R)

## 비즈니스 맥락 | Business Context

GDP 하나로 국가 발전 수준을 평가하는 것은 한계가 있습니다.
이 프로젝트는 글로벌 시장 진출 전략, 투자 리스크 분류, 국제 정책 타겟팅 등 실무에서 제기되는 질문을 데이터로 접근합니다:

"거버넌스, 경제 안정성, 사회 인프라 등 다차원 지표를 활용하면, 167개국을 의미 있는 구조적 그룹으로 세분화할 수 있는가?"

단순 순위 매기기가 아닌 **잠재적 구조 패턴(latent structure)**을 발견하는 비지도 학습 접근법을 사용했습니다. 이 방법론은 고객 세분화(customer segmentation), 시장 그룹화 등 비즈니스 분석에서 광범위하게 활용됩니다.


GDP alone fails to capture the full picture of national prosperity.
This project addresses a question relevant to global market strategy, investment risk classification, and policy analysis:

**"Can countries be structurally segmented into meaningful development groups using multidimensional prosperity indicators?"**

Using K-Means clustering on 12 macro-level indicators across 167 countries, the analysis identifies latent structural groupings — the same segmentation methodology used in customer analytics, market classification, and operational benchmarking.

## 주요 결과 | Key Findings
- 엘보우 기법(Elbow Method)으로 최적 클러스터 수 K = 3 결정

  Optimal cluster count K = 3 identified via Elbow Method (WCSS inflection point)
- 3개 국가 그룹이 확인됨: 선진 경제권 / 전환 경제권 / 구조적 취약 경제권

  Three structurally distinct country groups identified: Advanced / Transitional / Structurally Constrained
- 거버넌스(Governance)와 경제 품질(EconomicQuality)이 클러스터 간 가장 큰 차별 변수로 식별됨

  Governance and EconomicQuality were the dominant separating variables across cluster centroids
- 클러스터 분류 결과가 실제 지역별 발전 지형(북미·서유럽 vs 동유럽·남미 vs 사하라 이남 아프리카)과 강하게 일치

  Cluster assignments align strongly with real-world global development geography
- 번영은 경제 지표만으로 설명되지 않으며, 거버넌스·사회 자본·제도적 안정성이 함께 작용하는 시스템적 구조임을 확인

  Prosperity is systemic — institutional and social dimensions co-drive outcomes beyond economic metrics alone

## 클러스터 결과 요약 | Cluster Summary
 
| 클러스터 | 특성 | 대표 지역 |
|---|---|---|
| **Cluster 1** 선진 경제권 | 높은 거버넌스·안전·경제 품질, 낮은 내부 분산 | 북미, 서유럽, 오세아니아 |
| **Cluster 2** 전환 경제권 | 대부분 지표 중간 수준, 불균등한 성장 구조 | 동유럽, 남미, 아시아 일부 |
| **Cluster 3** 구조적 취약 경제권 | 낮은 거버넌스·경제 품질, 높은 내부 분산 | 사하라 이남 아프리카, 남아시아 일부 |
  
| Cluster | Characteristics | Geography |
|---|---|---|
| **Cluster 1** Structurally Advanced | High governance·safe security·strong economic quality, Homogeneous performance | North America, Western Europe, Oceania |
| **Cluster 2** Transitional/Emerging | Moderate scores, Moderate internal variance | Latin America, Eastern Europe, parts of Asia |
| **Cluster 3** Structurally Constrained | Low governance·economic quality, Higher variability | Sub-Saharan Africa, parts of South Asia |

## Datasets

Source: __2023 Global Country Development & Prosperity Index__ (167 countries, 12 indicators)
- 167개국 × 12개 다차원 번영 지표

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

> `AverageScore` 제외 — 12개 지표의 합성값이므로 중복 정보

## Analytical Framework

### Step 1. 탐색적 데이터 분석 | Exploratory Data Analysis (EDA)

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

### Step 2. 전처리 | Data Preprocessing
Since K-means relies on Euclidean distance, all variables were normalized to ensure scale consistency.

K-Means는 유클리드 거리 기반이므로 변수 단위 차이에 의한 왜곡 방지를 위해 전체 변수 정규화(normalization) 수행

![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/normalization.png)

Without normalization, variables with larger ranges (e.g., EconomicQuality) would dominate distance calculations.

정규화 없이 진행 시 값의 범위가 큰 변수(예: EconomicQuality)가 거리 계산을 지배하는 문제 발생

### Step 3. 클러스터 수 결정 | Optimal K Selection

The Elbow Method was used to evaluate within-cluster sum of squares (WCSS).

엘보우 기법(Elbow Method) 적용 — WCSS(Within-Cluster Sum of Squares) 감소율 분석

- The number of clusters, K, is chosen at the point where the gain will drop giving an angle in the graph. As k increases, W(within-cluster sum of squares) decreases. We look for the “elbow” point, which is the point where the rate of decrease in W starts to level off. Therefore, our optimal value for k is 3. The total within-cluster sum of squares drops sharply at this point and then begins to level off, suggesting that adding more clusters beyond this point does not significantly improve the variance explained.

![alt text](https://github.com/yerimoh-23/2023-Global-Development-Prosperity/blob/main/Graphs/elbow%20method.png)

The curve showed a clear inflection at **K = 3**

This suggests that three clusters capture the primary structural segmentation of global prosperity without unnecessary complexity.

K=3에서 명확한 변곡점 확인 → 추가 클러스터가 설명력을 유의미하게 개선하지 않음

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

## 지리적 분포 | Choropleth Map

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

## 한계 및 향후 개선 | Limitations & Future Improvements
- K-Means는 구형(spherical) 클러스터 가정 — 비구형 분포에 취약

  K-Means assumes spherical clusters (Euclidean boundary)
- 초기값(initialization) 민감성 존재

  Sensitive to initialization
- 실루엣 점수(Silhouette Score) 미적용 → 향후 클러스터 품질 정량 검증 추가 필요

  Silhouette score not implemented (future improvement)
- PCA 시각화로 클러스터 분리 가능성 추가 탐색 가능

  PCA visualization could improve cluster separability analysis
- 계층적 클러스터링(Hierarchical), GMM 등 대안 모델과의 비교 분석 권장

  Alternative clustering (Hierarchical, GMM) comparison recommended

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
