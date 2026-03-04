The system is structured into four primary conceptual layers.


## 1. Data & Cleaning Layer (`analysis/cleaning`)

Responsible for:

- Parsing nested JSON structures  
- Handling missing values  
- Normalizing entity attributes  
- Producing structured tabular representations  

This layer is independent of Flask and machine learning logic.

## 2. Feature Engineering & ML Layer (`analysis/features`, `analysis/models`)

Responsible for:

- Encoding categorical variables  
- Creating derived structural features  
- Constructing entity feature vectors  
- Implementing machine learning algorithms from scratch  

All ML implementations are framework-agnostic and testable independently.

## 3. Orchestration Layer (`analysis/orchestration`)

Acts as the application logic layer.

Responsibilities include:

- Triggering preprocessing when required  
- Managing feature pipelines  
- Executing model training or clustering  
- Returning structured outputs to the web layer  

This layer isolates the analytical pipeline from the presentation layer.

## 4. Web Layer (`app/`)

Implements the Flask interface:

- Defines HTTP routes  
- Handles user requests  
- Passes parameters to orchestration layer  
- Renders templates and visual outputs  

No data processing or ML logic resides in this layer.