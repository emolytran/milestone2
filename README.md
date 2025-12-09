## Milestone 2
This repository contains a Jupyter Notebook researching data from the Diabetes Health Indicators Dataset, derived from the CDC's 2015 Behavioral Risk Factor Surveillance System (BRFSS) and hosted on Kaggle: https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset 
### Instructions
After cloning this repository, install the following packages and run the notebook cell-by-cell to reproduce the analysis
```python
# create virtual environment
python -m venv ./.venv
# activate virtual environment
source .venv/bin/activate
# install dependencies
pip install -r requirements.txt
```
### Analysis and Key Findings
- BMI: Based on the graph looking at BMI Distribution by Diabetes Status, results show that there is a higher density around the 30-40 BMI range for people with diabetes. Those who were non-diabetic tended to cluster around a lower BMI range. Both groups taper off towards very high BMI levels, but diabetics remain consistently higher. 
- Physical Activity: It was found that 63.05% of people with diabetes reported physical activity within the past 30 days. Meanwhile, 77.69% of non-diabetic individuals reported physical activity.
- High Cholesterol: When looking at rates of high cholesterol, 67% of diabetics reported having high cholesterol, while non-diabetics reported 38%.
