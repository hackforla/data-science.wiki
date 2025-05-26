---
### Issues used in the creation of this page
(Some of these issues may be closed or open/in progress.)
- [#156](https://github.com/hackforla/data-science/issues/156)

# Welcome to Machine Learning!
Congratulations on taking a big step toward becoming a machine learning practitioner! In addition to working with the provided material, be sure to take advantage of all of the learning support available to you, including tips from other experts in machine learning. While this guide should be enough to get you up and running, not every single term and concept is defined or explained for brevity. You should Google things you don't understand when you encounter that.

# What is Machine Learning?
Machine Learning is a way of taking data and turning it into insights. We use computer power to analyze examples from the past to build a model that can classify or predict the result for new examples. We encounter machine learning models every day. For example, when Netflix recommends a show to you, they use a model based on what you and other users have watched to predict what you would like. When Amazon chooses a price for an item, they use a model based on how similar items have sold in the past. When your credit card company calls you because of suspicious activity, they use a model based on your past activity to recognize anomalous behavior.

The formal definition of Machine Learning is "to perform a task or calculation without an explicit program". That is, machine learning does not proceed with rules that lead to a determined outcome. Instead, mathematical algorithms are trained on data that then can predict the class or value of unseen data when it is passed to a trained model. 

In this Wiki we will cover the ML process and lifecycle, starting from the beginning and proceeding in order through the steps necessary to get an ML system working. They are:

1) Problem Statement/Requirements
2) Data, EDA, and Preprocessing
3) Feature Engineering and Feature Selection
4) Model Training and Selection
5) Hyperparameter Tuning and Model Evaluation
6) Deployment
7) Post-Deployment

Each section will have an explanation, and some sample code. What is important is to grasp the principles. Other manuals on machine learning may have a different number of steps but I have combined them in a rational way so you only have 7 to memorize. Today Machine Learning projects are done very easily with the use of ChatGPT or another LLM so there will be some discussion about how to do this interleaved into the detailed steps of the ML process. When you are done with this wiki you will be able to take a pool of data, and head over to ChatGPT to generate code to create a dataset, perform steps 1-7 and get a model ready to perform predictions, also known as inference.

Let's start with a brief description of each of these 7 steps:

# Machine Learning Implementation Guide

### 1. Requirements & Problem Definition
Define the business problem, success metrics, and project scope. Determine whether you need supervised, unsupervised, or reinforcement learning. Establish performance benchmarks and constraints like latency, accuracy requirements, and resource limitations.

### 2. Data Collection, Exploration & Preprocessing
Gather relevant datasets from internal systems, public sources, or third-party providers while ensuring legal compliance and data quality. Perform exploratory data analysis to understand distributions, patterns, and anomalies. Handle missing values, remove duplicates, normalize numerical features, and encode categorical variables appropriately. It's very important to scale features that fall in a range far outside the range of other variables. Scaling is just generally good practice for an ML to learn better and makes training much faster.
- **Data Splitting**: Here you divide your dataset into training, validation, and test sets with proper stratification for classification problems and time-based splits for temporal data. The training set is to prepare and teach the model, the validation set is to tune the model, and the test set is provide the final performance metrics of how the model is doing. What's not included here? Unseen data. This is the data that will come in later on during deployment when the model is actually in service. 

### 3. Feature Engineering & Selection
Create new features from existing data through transformations, combinations, or domain-specific calculations. Generate polynomial features, interaction terms, or time-based features as relevant to your problem. Identify the most relevant features using statistical tests, correlation analysis, or model-based importance scores, removing redundant or irrelevant features to improve model performance. Here you should measure feature importance using tools such as a correlation matrix, mutual information scores, and Random Forest rankings. Once you have this you can do Recursive Feature Elimination as you move into step 4.

### 4. Model Selection & Training
Choose appropriate algorithms based on your problem type, data size, and interpretability requirements. Train multiple candidate models including linear models, tree-based methods, and neural networks.


### 5. Hyperparameter Tuning, Evaluation & Validation
Optimize model parameters using techniques like grid search, random search, or Bayesian optimization with cross-validation to ensure robust parameter selection. Assess model performance using appropriate metrics and compare models using statistical tests, considering business-relevant metrics beyond accuracy. Understand feature importance, model predictions, and potential biases while validating model behavior on edge cases to ensure results align with domain knowledge and business logic. There is also a special data splitting technique called K-Fold cross validation that works well for hyperparameter tuning, where the data is split into k folds where k = 5 to 10 usually. More information at the below link:

![K-Fold Cross Validation](https://miro.medium.com/v2/resize:fit:720/format:webp/0*4Kx7gSi8lvab825d.png)  

*Image 1: K-Fold Cross Validation*    
*Image Credit:  [K-Fold Cross Validation at Medium](https://medium.com/@lakshmiprabharamesh1993/working-of-k-fold-cross-validation-c2174a14823e)*  

There is also a variant of K-Fold validation for multi-class or imbalanced class problems called Stratified K-Fold that is important to use for your model to learn correctly when trained for these problems. This preserves the class proportions across all folds:

![Stratified K-Fold Cross Validation](https://dataaspirant.com/wp-content/uploads/2020/12/8-Stratified-K-Fold-Cross-Validation-2048x1376.png)
*Image 2: Stratified K-Fold Cross-Validation*  
*Image Credit: [Cross-Validation at Data Aspirant](https://dataaspirant.com/cross-validation/)*

When datasets are small, we use a technique called "Leave-One-Out Validation", which you can read about at the above link if you are facing that problem, for instance, if your dataset is only 100 observations or fewer.

### 6. Deployment & Integration
Deploy the model to production environments using appropriate infrastructure. Implement APIs, batch processing pipelines, or real-time serving systems. Consider scalability and security requirements. You may also want to containerize your app/model with Docker to ensure portability and reproducibility.

### 7. Post-Deployment
Monitor model performance, data drift, and system health in production with alerts for performance degradation. Establish procedures for model retraining and updates. Document the entire pipeline, model assumptions, and deployment procedures while maintaining version control, testing protocols, and regulatory compliance.  


Now let's look deeper into each section with an eye to detail and implementation.

<br>
<br>
<br>
---

## 1. Problem Statement/Requirements

What are you trying to prove? What are you trying to do? Usually the task of the Machine Learning Engineer is to answer the questions posed by the Data Scientist and the Data Engineer. Once the question has been answered, a trained model can be put into service to perform some task that is usually integrated into an app or online workflow.

It's important to ask a lot of questions upfront about what/who/when and especially WHY are we seeking to create predictions. There are functional and non-functional requirements:

**Functional requirements** define what a system should do - the specific behaviors, features, and capabilities it must provide. They describe the system's functionality from the user's perspective and answer "what" the system needs to accomplish.

Examples of functional requirements:
- A user must be able to log in with username and password
- The system shall calculate tax based on current rates
- Users can search products by category, price range, or keyword
- The application must generate monthly sales reports
- Customers can add items to a shopping cart and checkout

**Non-functional requirements** define how a system should perform - the quality attributes, constraints, and criteria that determine how well the system operates. They describe the system's performance characteristics and answer "how well" the system should work.

Examples of non-functional requirements:
- The system must respond to user requests within 2 seconds (performance)
- The application should be available 99.9% of the time (reliability)
- The system must handle 10,000 concurrent users (scalability)
- All data must be encrypted during transmission (security)
- The interface should be intuitive for users with basic computer skills (usability)
- The system must work on Windows, Mac, and Linux (compatibility)

**Key differences:**

Functional requirements are typically easier to test with clear pass/fail criteria - either the login feature works or it doesn't. Non-functional requirements often involve measurable thresholds and can be more subjective - determining if something is "user-friendly enough" requires more nuanced evaluation.

Both types are crucial for successful system development. Functional requirements ensure the system does what users need, while non-functional requirements ensure it does so in an acceptable manner that meets business and technical constraints. 

Remember you want to start from the kind of questions the stakeholders were (or should have been) asked: What is your need? want? current experience, complaints, etc.? Stakeholders include Hack For LA, owners, users, vendors, third parties, etc. Also keep in mind you should specify your proposed research approaches to finding the best way to answer the question, and which technology solutions you are considering so that when you present the requirements write-up to the team or a superior for feedback you can get perspective. It's very important to get feedback if you can from your users or future users (and in an agile way if possible) and proceed from that input.

An important non-functional requirement is determining the necessary performance level of the system. What is the sufficient level of accuracy (for balanced classes questions), F1 accuracy score (for imbalanced classes when False Positives and False Negatives are equally important) or FBeta score (when False Positives or False Negatives have one more important than another there is a weighting included called Beta)? Remember:

These are the four outcomes in a binary classification confusion matrix:

**True Positive (TP)**: The model correctly predicted the positive class. The actual label was positive, and the model predicted positive.
- Example: A spam detector correctly identifies an email as spam when it actually is spam.

**True Negative (TN)**: The model correctly predicted the negative class. The actual label was negative, and the model predicted negative.
- Example: A spam detector correctly identifies an email as not spam when it actually isn't spam.

**False Positive (FP)**: The model incorrectly predicted the positive class. The actual label was negative, but the model predicted positive. Also called a "Type I error."
- Example: A spam detector incorrectly flags a legitimate email as spam.

**False Negative (FN)**: The model incorrectly predicted the negative class. The actual label was positive, but the model predicted negative. Also called a "Type II error."
- Example: A spam detector fails to identify an actual spam email, letting it through to the inbox.

**Visual representation is called a "Confusion Matrix":**

![Confusion Matrix](https://images.prismic.io/encord/edfa849b-03fb-43d2-aba5-1f53a8884e6f_image5.png?auto=compress,format)
    
*Table 1: A Confusion Matrix*  
*Image Credit: [Confusion Matrix by Manisha Sirsat](https://manisha-sirsat.blogspot.com/2019/04/confusion-matrix.html)*  

These metrics form the foundation for calculating important evaluation measures like:  

- **Accuracy** = (TP + TN) / (TP + TN + FP + FN)  measures overall correctness of predictions.
- **Precision** = TP / (TP + FP) measures how many positive predictions were actually correct.
- **Recall (Sensitivity)** = TP / (TP + FN) measures how many of the actual positives were correctly identified.
- **Specificity** = TN / (TN + FP) measures how many actual negatives were correctly identified.

The relative importance of minimizing FP versus FN depends on your specific use case and the costs associated with each type of error. So the performance level required of your model can be dictated by any of the above metrics, individually or in conjunction. Also, performance is typically measured in custom metrics, or in metrics that matter to project, as in dollars and cents or click-throughs, transactions, conversions, etc.

**Summary of Step 1**

In short, the requirements stage involves defining the business problem clearly, determining the appropriate machine learning approach (supervised, unsupervised, or reinforcement learning), establishing success metrics and performance benchmarks, and identifying constraints such as latency, accuracy requirements, and resource limitations. To formulate an effective problem statement for machine learning, you should specify the business objective in measurable terms, define what constitutes success with concrete metrics, identify the target variable or outcome you want to predict or optimize, describe the available data sources and any known limitations, establish the acceptable trade-offs between different types of errors (such as false positives versus false negatives), and outline operational constraints including deployment requirements, computational resources, and timeline expectations. A well-crafted problem statement serves as the foundation for all subsequent decisions in the machine learning pipeline, ensuring that technical efforts align with business value and that the final solution addresses the actual problem rather than just demonstrating technical capability. This is a team document that should result from many meetings and possibly the input of many parties. It is a proposal for what to do and will guide the project through the remaining steps in the process. Having a requirements document that is satisfactory and approved by management is critically important for you to deliver what is expected and the success of your project will be measured by what was agreed to in this document.

How to move forward? Brainstorm on your own and with your team about the problem statement and then the requirements, and once you have a draft of them both put them into ChatGPT or your favorite chatbot (as of this writing Claude Opus 4 is better at coding tasks) and explain your project to the LLM. Then at the end of the prompt ask it what kind of questions you should be asking to expand your document, and what other considerations exist for the question you are trying to answer.

<br>
<br>
<br>
 ---

## 2. Data

The Data phase comes next, and is aimed at finding and preparing the right data to answer the question posed with the problem statement. The task can be roughly divided into the following sections:

# Data Phase of the Machine Learning Lifecycle

## **2. Data Collection, Exploration & Preprocessing**

### **2.1 Data Collection & Acquisition**
**Objective**: Gather comprehensive, relevant datasets that align with your problem definition and business objectives.

**Key Tasks:**
- Identify and catalog all available data sources (internal databases, APIs, public datasets, third-party providers)
- Establish data access permissions and legal compliance frameworks
- Set up data ingestion pipelines and storage infrastructure
- Document data lineage and provenance for reproducibility

**Critical Questions to Ask:**
- What data do we actually need versus what's available?
- Are there legal, privacy, or ethical constraints on data usage?
- How fresh does the data need to be, and can we maintain that freshness?
- What are the costs associated with acquiring and storing this data?
- Do we have sufficient volume for our modeling approach?

### **2.2 Data Quality Assessment**
**Objective**: Evaluate the reliability, completeness, and suitability of collected data.

**Key Tasks:**
- Conduct comprehensive data profiling and quality audits
- Identify data integrity issues, inconsistencies, and anomalies
- Assess completeness rates across all variables
- Validate data against business rules and domain knowledge
- Document data quality metrics and establish monitoring processes

**Critical Questions to Ask:**
- What percentage of our data is missing, and is it missing at random?
- Are there systematic biases in our data collection process?
- How representative is our sample of the target population?
- What data quality thresholds are acceptable for our use case?
- Can we trust the source systems and data generation processes?

### **2.3 Exploratory Data Analysis (EDA)**
**Objective**: Understand data distributions, relationships, patterns, and anomalies to inform preprocessing and modeling decisions.

**Key Tasks:**
- Generate descriptive statistics for all variables
- Create visualizations to understand distributions and relationships
- Identify outliers, skewness, and unusual patterns
- Analyze correlations between features and with target variables
- Investigate temporal patterns and seasonality in time-series data
- Examine class distributions for classification problems

**Critical Questions to Ask:**
- What story is the data telling us about our problem domain?
- Are there unexpected patterns that challenge our assumptions?
- Which features show the strongest relationships with our target variable?
- Are there obvious data leakage issues or unrealistic correlations?
- What domain expertise do we need to properly interpret these patterns?

### **2.4 Data Preprocessing & Feature Engineering**
**Objective**: Transform raw data into a format suitable for machine learning algorithms while preserving important information.

**Key Tasks:**
- **Missing Value Treatment**: Implement appropriate strategies (deletion, imputation, or indicator variables) based on missingness patterns
- **Duplicate Removal**: Identify and handle exact and near-duplicate records
- **Outlier Management**: Decide whether to remove, transform, or keep outliers based on domain context
- **Feature Scaling**: Normalize or standardize numerical features, especially when they span vastly different ranges
- **Categorical Encoding**: Apply appropriate encoding techniques (one-hot, label, target, or embeddings)
- **Feature Creation**: Derive new features through domain knowledge, mathematical transformations, or automated methods
- **Temporal Feature Engineering**: Extract relevant time-based features for temporal data

**Critical Questions to Ask:**
- What's the most appropriate way to handle missing data without introducing bias?
- Should outliers be treated as errors or valuable edge cases?
- Which scaling method best preserves the information we need?
- Are we creating any features that could lead to data leakage?
- How do we balance feature complexity with model interpretability?

### **2.5 Data Splitting Strategy**
**Objective**: Create appropriate train/validation/test splits that enable unbiased model evaluation and proper hyperparameter tuning.

**Key Tasks:**
- **Training Set (60-70%)**: Used for model training and parameter learning
- **Validation Set (15-20%)**: Used for hyperparameter tuning and model selection
- **Test Set (15-20%)**: Used for final, unbiased performance evaluation
- Implement proper stratification for classification problems to maintain class balance
- Use time-based splits for temporal data to prevent data leakage
- Consider cross-validation strategies for small datasets

**Critical Questions to Ask:**
- Is our split strategy appropriate for our data's temporal or hierarchical structure?
- Are we maintaining representativeness across all splits?
- Have we avoided any form of data leakage between sets?
- Is our test set large enough to provide reliable performance estimates?
- Should we consider specialized splitting strategies (e.g., group-based splits)?

### **2.6 Data Documentation & Versioning**
**Objective**: Establish comprehensive documentation and version control for reproducible ML workflows.

**Key Tasks:**
- Create detailed data dictionaries and schema documentation
- Document all preprocessing steps and transformations applied
- Implement data versioning and lineage tracking
- Establish data governance policies and access controls
- Create reproducible data preparation pipelines

**Critical Questions to Ask:**
- Can someone else reproduce our data preparation process exactly?
- How will we track changes in our data over time?
- What happens when new data sources become available?
- How do we ensure data privacy and security throughout the process?
- What metadata do we need to capture for future model updates?

### **2.7 Validation & Sign-off**
**Objective**: Ensure data readiness before proceeding to model development.

**Key Tasks:**
- Conduct final data quality checks and validation
- Review preprocessing decisions with domain experts
- Verify that data splits maintain statistical properties
- Confirm alignment between processed data and business objectives
- Document any assumptions or limitations for downstream phases

**Critical Questions to Ask:**
- Are we confident this data can answer our original business question?
- Have we introduced any biases through our preprocessing choices?
- Do our features make intuitive sense from a domain perspective?
- What are the key limitations or blind spots in our prepared dataset?
- Are we ready to invest time and resources in model development with this data?

---

**Remember**: The quality of your data fundamentally determines the ceiling of your model's performance. Investing time in this phase pays dividends throughout the entire ML lifecycle. The unseen data that will arrive during deployment will test every assumption and decision made during this phase, so thorough preparation is crucial for long-term success.
