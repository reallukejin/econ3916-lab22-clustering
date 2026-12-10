# econ3916-lab22-clustering
# Clustering Economies with K-Means

## Objective

I grouped 209 countries by ten development indicators with K-Means and checked how well the groups match the World Bank's income classification.

## Methodology

- Downloaded 10 World Bank development indicators and kept 209 countries. [YOUR VALUE]% of the Gini values were missing and filled with the median.
- Standardized the indicators with `StandardScaler`, so that each one has mean 0 and standard deviation 1 and GDP doesn't dominate the distances.
- Fitted K-Means with K = 4 (`init='k-means++'`, `n_init='auto'`, `random_state=42`).
- Compared K from 2 to 10 with the elbow method (WCSS) and the silhouette score.
- Drew the clusters on the first two principal components.
- Cross-tabulated the clusters against the World Bank's four income groups.
- Wrote my own prompt asking an AI for a `choose_k` function that picks K by silhouette, and checked its output against my Part 4 numbers.

## Key Findings

- **Cluster sizes:** with K = 4, the clusters hold 53, 11, 51 and 94 countries.
- **Choosing K:** the silhouette was highest at K = 2 (0.2729), against 0.2065 at K = 4. The elbow chart has no sharp bend. Even the best silhouette is far below 1, so the groups overlap a lot and countries sit more on a continuum than in separate groups.
- **PCA:** the first two principal components keep 54.8% of the variance, so countries that look close on the chart can still be far apart in the ten dimensions.
- **Income groups:** one cluster is almost entirely High income (50 of 51 countries), and another is mostly Low and Lower-middle income (24 and 23 of 53). The 94-country cluster mixes 50 Upper-middle and 27 High-income economies, mostly small island, tourism and resource economies whose GNI clears the High-income line but whose other indicators look upper-middle. Some of these are there partly because their missing values were filled with the median.
- **AI function:** I needed one round. Every silhouette and both choices of K (2 for K = 2–10, 4 for K = 3–10) matched my numbers exactly, 0% apart. When I changed `n_init` to 10, K = 2 stayed the same, but the silhouettes from K = 3 on moved by up to 28% (at K = 5), and the chosen K for 3–10 went from 4 to 5. So K = 4 depends on the starting seed, not just the data.
