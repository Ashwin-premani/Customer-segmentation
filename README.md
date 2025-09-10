# Customer Segmentation with RFM & K-Means Clustering

This project performs customer segmentation for an online retail business using RFM (Recency, Frequency, Monetary) analysis and the K-Means clustering algorithm. The goal is to identify distinct customer groups based on their purchasing behavior to enable more effective, data-driven marketing strategies. 🎯

This analysis is based on the approach detailed in Ekrem Bayar's [RFM Analysis Kaggle Notebook](https://www.kaggle.com/code/ekrembayar/rfm-analysis-online-retail-ii).

***

##  Dataset 📦

The project uses the **"Online Retail II"** dataset, which contains transactional data for a UK-based online retailer between 2009 and 2011.

* **Source**: [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Online+Retail+II)
* **Attributes**: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`.

***

## Methodology ⚙️

The project follows a two-pronged approach to segment customers: a classic RFM scoring method and a machine learning-based clustering method.

### 1. Data Cleaning & Preprocessing
The raw transactional data was cleaned to ensure the quality of the analysis:
* Removed records with missing `CustomerID` values.
* Filtered out cancelled orders (transactions with invoice numbers starting with 'C').
* Created a `TotalPrice` column by multiplying `Quantity` and `UnitPrice`.

### 2. RFM Feature Engineering
Three key metrics were calculated for each customer to build their RFM profile:
* **Recency (R)**: The number of days since the customer's last purchase. A lower value indicates a more recent interaction.
* **Frequency (F)**: The total number of transactions made by the customer. A higher value signifies more frequent purchasing.
* **Monetary (M)**: The total amount of money spent by the customer. A higher value indicates a higher-spending customer.

### 3. Segmentation with K-Means Clustering
A machine learning approach was used to group customers into data-driven segments:
* **Scaling**: The RFM values were scaled using `StandardScaler` to ensure that each feature contributed equally to the clustering process.
* **Elbow Method**: This technique was used to find the optimal number of clusters for the dataset. The "elbow" point in the plot indicated that **k=3** was the most suitable number of segments.
    ![Elbow Method Plot](path/to/your/elbow_plot.png)
* **K-Means Algorithm**: The K-Means algorithm was applied to the scaled RFM data to partition the customers into 3 distinct clusters.

***

## Results & Cluster Profiles 📊

The K-Means clustering revealed three primary customer segments with distinct behavioral patterns.

![Customer Segmentation Scatter Plot](path/to/your/scatter_plot.png)

* ### Cluster 2: 🏆 Champions / VIPs
    * **Characteristics**: Very low Recency, and exceptionally high Frequency and Monetary values.
    * **Interpretation**: This is the most valuable segment. They are extremely recent, purchase very frequently, and spend the most.
    * **Recommended Action**: Reward them with exclusive offers, early access to new products, and personalized communication.

* ### Cluster 0: 💖 Loyal Customers
    * **Characteristics**: Low Recency, high Frequency, and high Monetary value.
    * **Interpretation**: This group consists of recent, frequent, and high-spending customers who form the core loyal base.
    * **Recommended Action**: Nurture these relationships with loyalty programs, special promotions, and by asking for reviews to build social proof.

* ### Cluster 1: 😟 At-Risk Customers
    * **Characteristics**: Very high Recency, and low Frequency and Monetary values.
    * **Interpretation**: These customers have not made a purchase in a long time and have low overall engagement. They are at high risk of churning.
    * **Recommended Action**: Target them with personalized re-engagement campaigns, special discounts, or surveys to understand their inactivity.

***

## 🚀 How to Run

1.  **Clone the repository**:
    ```bash
    git clone <your-repository-url>
    ```
2.  **Install dependencies**:
    ```bash
    pip install pandas scikit-learn matplotlib seaborn
    ```
3.  **Run the Jupyter Notebook**:
    Open and execute the cells in the `customer segmentation.ipynb` notebook in a Jupyter environment.

***

## Acknowledgements

* This project's methodology is inspired by the excellent work of **Ekrem Bayar** in his [Kagle Notebook](https://www.kaggle.com/code/ekrembayar/rfm-analysis-online-retail-ii).
* Data provided by the [UCI Machine Learning Repository](https://archive.ics.uci.edu/ml/datasets/Online+Retail+II).
