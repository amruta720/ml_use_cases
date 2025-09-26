# ML Case Studies

## 

### **1. Starbucks Customer Loyalty Program**

Starbucks aims to enhance customer engagement and loyalty by delivering personalized offers and recommendations.

The goal is to analyze customer data to uncover patterns and preferences for tailoring marketing efforts and increase customer satisfaction by making each customer feel uniquely understood.

- **Objective**: To increase retention, boost sales, and enhance the customer experience.

**How to build**

: Cluster customers based on similar behaviors, identify the types of offers most likely to appeal to each group and develop a recommendation engine to generate personalized offers. Key tools include data management systems like SQL databases for structured data storage, Python for data processing and machine learning with libraries such as pandas and scikit-learn, and a platform like TensorFlow to develop and train the recommendation models.

GOAL: Increase customer engagement, retention, and sales through personalized offers

Understand the business problem:

1. what is the target outcome - offer acceptance, loyalty,CLV(Customer lifetime value),engagement
2. Who is the end user of the system - marketing team
3. What is success - Higher acceptance rate , more purchases and retention

## System Design/Architecture:

Data Layer —> Feature layer —> Model Layer —> serving layer —> Monitoring layer

BigQuery - Vertex AI -

1. Data Layer: 
Sources : Transactions, customer demographics, past offers, app/mobile activity
2. Feature Layer :
Generate features like RFM (Recency, Frequency,Monetary) , offer response history, seasonal trends
store processed features in feature store like Feast, amazon sagemaker, vertex AI for production

(feature store: centralised repository that stores curated features, feature stores interface between the raw data and the models
It takes raw data and then transforms it into features subsequently used for model training and inference)

1. Model Layer:
Clustering for customer segmentation (unsuperwised ML)
Predictive Model for offer acceptance (Superwised ML)
Recommendation Engine (collaborative,content-based, or  hybrid)
2. Serving layer: 
Batch recommendations or real time scoring for active users, personalized offers pushed via app, email, in-store
3. Monitoring layer:
Track metrics like offer acceptance, model accuracy, and drift over time
