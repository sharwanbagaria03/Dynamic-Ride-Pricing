# Dynamic Ride Pricing

A machine learning project that implements a dynamic pricing strategy for ride-sharing services using predictive modeling to optimize fares based on real-time market conditions.

## Overview

This project develops a data-driven approach to dynamically adjust ride fares in response to changing market factors. Currently, the ride-sharing company only uses ride duration to determine fares. This solution leverages historical data and machine learning techniques to create a more sophisticated pricing model that considers multiple factors affecting ride demand and supply.

## Dataset

The project uses historical ride data with the following features:
- **Number_of_Riders**: Current number of active riders
- **Number_of_Drivers**: Current number of available drivers  
- **Location_Category**: Urban, Suburban, or Rural
- **Customer_Loyalty_Status**: Regular, Silver, or Gold
- **Number_of_Past_Rides**: Customer's ride history
- **Average_Ratings**: Customer's average rating
- **Time_of_Booking**: Morning, Afternoon, Evening, or Night
- **Vehicle_Type**: Economy or Premium
- **Expected_Ride_Duration**: Estimated duration in minutes
- **Historical_Cost_of_Ride**: Target variable for prediction

## Objectives

1. **Predictive Modeling**: Develop accurate fare estimation models based on real-time market conditions
2. **Factor Analysis**: Investigate the impact of demand patterns, supply availability, and customer attributes on pricing
3. **Dynamic Implementation**: Create a responsive pricing strategy that maximizes revenue and customer satisfaction

## Methodology

### 1. Data Collection and Preprocessing
- Handle missing values and outliers
- Encode categorical variables
- Normalize numerical features
- Feature scaling and transformation

### 2. Feature Engineering
- Extract relevant features from existing data
- Create new features to enhance predictive power
- Analyze demand patterns and supply availability metrics

### 3. Model Selection
- Explore various machine learning algorithms:
  - Linear and polynomial regression
  - Random Forest and ensemble methods
  - Gradient boosting (XGBoost, CatBoost)
  - Neural networks

### 4. Model Training and Evaluation
- Train models on preprocessed dataset
- Evaluate performance using:
  - Mean Absolute Error (MAE)
  - Root Mean Squared Error (RMSE)
  - R-squared score
  - Cross-validation techniques

### 5. Dynamic Pricing Implementation
- Deploy trained model for real-time fare adjustment
- Monitor performance and adapt to changing conditions
- Ensure optimal pricing for each ride scenario

## Project Structure

```
Dynamic Ride Pricing/
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── ride-dynamic-pricing.ipynb         # Main analysis notebook
├── dynamic_pricing.csv               # Dataset
├── best_model.pkl                    # Trained model (serialized)
├── scaler.pkl                        # Feature scaler (serialized)
└── catboost_info/                    # CatBoost training logs
    ├── learn/
    ├── test/
    ├── tmp/
    └── catboost_training.json
```

## Installation

1. Clone or download this repository
2. Install required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Data Analysis**: Open `ride-dynamic-pricing.ipynb` in Jupyter Notebook or JupyterLab
2. **Run Analysis**: Execute all cells to perform the complete analysis pipeline
3. **Model Training**: The notebook includes data preprocessing, feature engineering, model training, and evaluation
4. **Predictions**: Use the trained model (`best_model.pkl`) for making fare predictions on new data

### Making Predictions

```python
import pickle
import pandas as pd

# Load the trained model and scaler
with open('best_model.pkl', 'rb') as f:
    model = pickle.load(f)

with open('scaler.pkl', 'rb') as f:
    scaler = pickle.load(f)

# Prepare new data for prediction
new_data = pd.DataFrame({
    'Number_of_Riders': [75],
    'Number_of_Drivers': [30],
    'Location_Category': ['Urban'],
    'Customer_Loyalty_Status': ['Gold'],
    'Number_of_Past_Rides': [45],
    'Average_Ratings': [4.2],
    'Time_of_Booking': ['Evening'],
    'Vehicle_Type': ['Premium'],
    'Expected_Ride_Duration': [60]
})

# Make prediction
predicted_fare = model.predict(new_data)
print(f"Predicted fare: ${predicted_fare[0]:.2f}")
```

## Key Features

- **Multi-factor Analysis**: Considers demand, supply, location, customer loyalty, and time factors
- **Advanced ML Models**: Implements state-of-the-art algorithms including CatBoost
- **Real-time Capability**: Designed for dynamic pricing in production environments
- **Performance Optimization**: Includes model serialization for fast inference
- **Comprehensive Evaluation**: Multiple metrics and validation techniques

## Results

The project delivers:
- Trained machine learning models with performance metrics
- Feature importance analysis showing key pricing factors
- Serialized models ready for production deployment
- Comprehensive analysis of pricing patterns and trends

## Technologies Used

- **Python 3.x**: Core programming language
- **Pandas & NumPy**: Data manipulation and numerical computing
- **Scikit-learn**: Machine learning algorithms and evaluation
- **CatBoost**: Gradient boosting for categorical features
- **Matplotlib & Seaborn**: Data visualization
- **Jupyter Notebook**: Interactive development environment

## Future Enhancements

- Real-time data integration
- A/B testing framework for pricing strategies
- Geographic expansion with location-specific models
- Integration with ride-sharing APIs
- Advanced time series forecasting for demand prediction

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is for educational and portfolio purposes. Please ensure compliance with data usage policies when adapting for commercial use.

## Contact

For questions or collaboration opportunities, please reach out through the repository's issue tracker.
