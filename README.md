# Personalized Food Recommendation System
## An Explainable AI Framework for Personalized Packaged Food Recommendation

## 1. Project Overview

The Personalized Food Recommendation System is an AI-powered application designed to help users make informed decisions about packaged food products based on their nutritional composition, ingredients, additives, and individual health preferences.

The system integrates Machine Learning and Explainable Artificial Intelligence (XAI) to analyze food products, predict their Nutri-Score grades (A–E), and explain the factors influencing each prediction.

It combines nutritional analysis, ingredient evaluation, and personalized decision support to provide users with understandable insights into packaged food products.

The primary objective is to improve food-label transparency and help users identify products that better align with their nutritional requirements and health preferences.

## 2. Key Features

- **Product Search:** Search and retrieve packaged food products using the Open Food Facts API.
- **Nutritional Analysis:** Evaluate nutritional attributes, including energy, fats, saturated fats, carbohydrates, sugars, fiber, proteins, and salt.
- **Nutri-Score Prediction:** Predict Nutri-Score grades (A–E) using a trained XGBoost classification model.
- **Explainable AI:** Apply SHAP to interpret model predictions and identify the nutritional factors influencing the results.
- **Ingredient Analysis:** Analyze product ingredients, food additives, and preservatives using an ingredient knowledge base.
- **Personalized Recommendations:** Evaluate food products according to user-specific health preferences.
- **Product Comparison:** Compare nutritional compositions and analysis results across different packaged food products.
- **Decision Support:** Present understandable nutritional insights to support informed food choices.

## 3. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular, TypeScript, HTML, CSS |
| Backend | Java, Spring Boot |
| Machine Learning | Python, XGBoost |
| Explainable AI | SHAP |
| Database | MySQL |
| External Data Source | Open Food Facts API |
| Build Tool | Maven |
| API Testing | Postman |
| Version Control | Git, GitHub |

## 4. System Architecture

The application follows a modular architecture that separates the frontend, backend, database, and machine learning components.

### Frontend Layer
Developed using Angular, this layer provides the user interface for product searching, nutritional analysis, product comparison, and personalized recommendations.

### Backend Layer
Developed using Java and Spring Boot, this layer manages REST APIs, application business logic, product information, user preferences, database operations, and communication with the machine learning service.

### Machine Learning Layer
Developed using Python, this layer processes nutritional attributes, performs Nutri-Score classification using XGBoost, and generates prediction explanations using SHAP.

### Database Layer
MySQL is used to store application data, including product information and user-related preferences.

### Architecture Workflow

```text
                  User
                   |
                   v
            Angular Frontend
                   |
                   v
            Spring Boot Backend
                   |
          +--------+--------+
          |                 |
          v                 v
   Open Food Facts       MySQL
         API
          |
          v
    Product Data
          |
          v
    Nutritional Analysis
          |
          v
    Python ML Service
          |
          v
     XGBoost Model
          |
          v
   Nutri-Score Prediction
          |
          v
      SHAP Analysis
          |
          v
   Explainable Insights
          |
          v
  Personalized Recommendations
          |
          v
       Angular UI
```

## 5. Machine Learning Implementation

The project uses the Open Food Facts dataset to develop and evaluate machine learning models for Nutri-Score classification.

### Dataset Information

| Attribute | Details |
|---|---|
| Dataset Source | Open Food Facts |
| Cleaned Dataset Size | 195,025 records |
| Input Features | 8 nutritional attributes |
| Target Variable | nutrition_grade_fr |
| Classification Type | Multiclass Classification |
| Target Classes | A, B, C, D, E |

### Input Features

The following nutritional attributes are used as input features:

1. Energy (per 100g)
2. Fat (per 100g)
3. Saturated Fat (per 100g)
4. Carbohydrates (per 100g)
5. Sugars (per 100g)
6. Fiber (per 100g)
7. Proteins (per 100g)
8. Salt (per 100g)

### Model Evaluation

Multiple machine learning algorithms were trained and evaluated to identify a suitable model for Nutri-Score classification.

| Machine Learning Algorithm | Accuracy |
|---|---:|
| Random Forest Classifier | 94.18% |
| XGBoost Classifier | 94.34% |
| Support Vector Machine (SVM) | 88.96% |

**Selected Model: XGBoost Classifier**

XGBoost achieved the highest accuracy of 94.34% among the evaluated models in the reported experiment.

The selected model is used to predict the Nutri-Score grade of packaged food products based on their nutritional composition.

## 6. Explainable Artificial Intelligence (XAI)

The system incorporates SHAP (SHapley Additive exPlanations) to make machine learning predictions more interpretable.

Rather than providing only a predicted Nutri-Score, SHAP helps explain how individual nutritional features contribute to the model's prediction.

Key capabilities include:

- Identifying important nutritional features influencing predictions.
- Understanding positive and negative feature contributions.
- Explaining individual product predictions.
- Improving transparency and interpretability of machine learning results.

This approach makes the system more informative by helping users understand why a particular food product receives a specific prediction.

## 7. Ingredient and Additive Analysis

In addition to nutritional analysis, the system incorporates an ingredient knowledge base to evaluate product ingredients, additives, and preservatives.

This component aims to:

- Identify listed food additives and preservatives.
- Provide relevant information about identified ingredients.
- Highlight ingredients that may require additional attention.
- Support product evaluation alongside nutritional information.

The ingredient analysis complements the machine learning-based nutritional assessment rather than replacing it.

## 8. External API Integration

The application integrates with the Open Food Facts API to retrieve packaged food product information.

The API provides access to:

- Product names and brands.
- Product ingredients.
- Nutritional composition.
- Product categories.
- Product images.
- Available Nutri-Score information.

**Resources:**
- [Open Food Facts Website](https://world.openfoodfacts.org/)
- [Open Food Facts API Documentation](https://openfoodfacts.github.io/openfoodfacts-server/api/)

## 9. Project Objectives

- Develop an AI-powered system for packaged food analysis.
- Predict Nutri-Score grades using machine learning.
- Improve prediction transparency through Explainable AI.
- Analyze food ingredients, additives, and preservatives.
- Provide personalized recommendations based on user preferences.
- Integrate machine learning capabilities into a full-stack web application.
- Support informed food selection through understandable nutritional insights.

## 10. Future Enhancements

- Improve personalized recommendation algorithms.
- Expand the ingredient and additive knowledge base.
- Enhance health-preference-based product evaluation.
- Integrate Large Language Models for natural-language explanations.
- Introduce advanced nutritional comparison and visualization.
- Expand the dataset and evaluate additional machine learning models.
- Develop a mobile-friendly application experience.

## 11. Project Resources

**Dataset:** [Open Food Facts Dataset](https://world.openfoodfacts.org/data)

**API Documentation:** [Open Food Facts API](https://openfoodfacts.github.io/openfoodfacts-server/api/)

## 12. Developer

**Sagar Gadave**

- GitHub: [sagargadave](https://github.com/sagargadave)
- Repository: [An Explainable AI Framework for Personalized Packaged Food Recommendation](https://github.com/sagargadave/An_Explainable_AI_Framework_for_Personalized_Packaged_Food_Recommendation)

---

If you find this project useful or interesting, consider giving the repository a star.
