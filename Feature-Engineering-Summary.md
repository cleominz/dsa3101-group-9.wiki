The original survey dataset contained 43 features, comprising various categorical, ordinal, numerical, and text-based responses. To prepare the data for clustering and segmentation, we performed comprehensive feature engineering, resulting in a refined set of 17 features. Key steps included:

Encoding Categorical Variables: Converted categorical features into numerical formats via encoding, making them suitable for clustering algorithms.

Scaling Features: Scaled all numerical features to the [0, 1] range to facilitate effective clustering, ensuring that all features contribute proportionally to the analysis.

Creating Interaction Features: Creation of various new features to capture complex guest behaviors and preferences, providing deeper insights into potential segments.

Feature Selection: Retained features most relevant to our objectives by assessing their correlation with overall_satisfaction and removing features with minimal relevance to our target outcomes, or significant lack of data.