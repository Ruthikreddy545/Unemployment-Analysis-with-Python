# 📊 Unemployment Analysis with Python

## 📌 Project Overview

This project analyzes unemployment trends in India using Python, exploratory data analysis and data visualization techniques. It focuses on state-wise unemployment, regional differences, rural and urban employment conditions, and the impact of COVID-19 on unemployment.

This project was developed as part of the **CodeAlpha Internship – Task 2**.

## 🎯 Project Objectives

- Analyze unemployment trends across Indian states.
- Examine unemployment changes during COVID-19.
- Compare rural and urban unemployment rates.
- Identify states and regions with high unemployment rates.
- Analyze monthly and quarterly unemployment patterns.
- Generate meaningful insights and recommendations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Colab | Project development |
| VS Code | Project organization |

## 📂 Dataset

The project uses two historical unemployment datasets:

- `Unemployment in India.csv`
- `Unemployment_Rate_upto_11_2020.csv`

The datasets contain information about:

- State
- Date
- Unemployment Rate
- Estimated Employed
- Labour Participation Rate
- Rural and Urban Areas
- Geographical Regions

The analysis covers available observations from 2019 and 2020.

### Dataset Source and Attribution

- **Dataset:** Unemployment in India
- **Kaggle Contributor:** Gokul Raj Kuppan
- **Original Data Source:** Centre for Monitoring Indian Economy (CMIE)
- **Dataset Link:** [Kaggle – Unemployment in India](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india)
- **Original Source:** [CMIE – Unemployment in India](https://unemploymentinindia.cmie.com/)
- **Licence:** Other (specified in description)

This project was developed for educational and portfolio purposes. All rights to the original datasets belong to their respective owners.

Users should download the original datasets from Kaggle and place both CSV files inside the `data/` folder before running the notebook.

## 🔄 Project Workflow

1. Project Setup
2. Import Required Libraries
3. Load the Datasets
4. Understand the Datasets
5. Data Cleaning and Preprocessing
6. Exploratory Data Analysis
7. Unemployment Data Visualization
8. COVID-19 Impact Analysis
9. Regional and Seasonal Trend Analysis
10. Key Insights and Recommendations
11. Project Documentation

## 📈 Data Visualizations

### Monthly Unemployment Trend

![Monthly Unemployment](visualizations/monthly_unemployment.png)

### COVID-19 Impact Analysis

![COVID-19 Impact](visualizations/covid_impact.png)

### Top 10 States with Highest Unemployment

![State Unemployment](visualizations/state_unemployment.png)

### Regional Unemployment Analysis

![Regional Unemployment](visualizations/regional_unemployment.png)

### State-wise Monthly Unemployment Heatmap

![Monthly Heatmap](visualizations/state_monthly_heatmap.png)

## 💡 Key Insights

- The average unemployment rate across the available 2020 observations was 12.24%.
- Haryana recorded the highest average unemployment rate of 27.48%, while Meghalaya recorded the lowest.
- May 2020 recorded the highest monthly average unemployment rate of 23.24%.
- Unemployment increased from 9.23% before lockdown to 22.75% during lockdown.
- The lockdown period recorded an increase of 13.52 percentage points, equivalent to a relative increase of 146.44%.
- Unemployment declined to 9.56% during the reopening phase.
- Puducherry experienced both the largest unemployment increase during lockdown and the largest reduction during reopening.
- Urban unemployment averaged 13.17%, compared with 10.32% in rural areas.
- The North region recorded the highest average unemployment rate of 15.89%, while the West recorded the lowest at 8.24%.

The reported averages are unweighted dataset averages and do not represent official national unemployment rates.

Detailed numerical findings are available in the Jupyter Notebook and `final_summary.csv`.

## 📋 Recommendations

- Promote targeted employment generation programs.
- Encourage skill development and vocational training.
- Strengthen rural and urban employment opportunities.
- Support businesses during economic disruptions.
- Develop region-specific employment strategies.
- Continuously monitor unemployment trends using data analytics.

## 📁 Project Structure

```
Unemployment_Analysis_with_Python/
│
├── data/
│   ├── Unemployment in India.csv
│   └── Unemployment_Rate_upto_11_2020.csv
│
├── visualizations/
│   ├── monthly_unemployment.png
│   ├── covid_impact.png
│   ├── state_unemployment.png
│   ├── regional_unemployment.png
│   └── state_monthly_heatmap.png
│
├── Unemployment_Analysis.ipynb
├── final_summary.csv
├── requirements.txt
└── README.md
```

## 🚀 How to Run the Project

1. Download or clone this repository.
2. Open the project folder.
3. Install the required libraries:

```bash
pip install -r requirements.txt
```

4. Open `Unemployment_Analysis.ipynb` in Google Colab, Jupyter Notebook or VS Code.
5. Ensure both datasets are available.
6. Run the analysis cells sequentially.

The notebook supports Google Colab and local Jupyter environments. In Google Colab, exported files are downloaded automatically. When running locally, exported files are saved in the project folder using exception handling.

## ⚠️ Project Limitations

- The datasets contain historical data from 2019 and 2020.
- Calculated unemployment averages are unweighted.
- Some states may have incomplete monthly observations.
- Long-term seasonal patterns cannot be reliably established.
- The analysis does not establish a causal relationship between COVID-19 and unemployment.

## 📝 Conclusion

This project demonstrates how Python and data analytics can transform raw unemployment data into meaningful insights through data cleaning, statistical analysis and visualization.

The analysis provides a better understanding of historical unemployment patterns, geographical differences and labour market changes during the COVID-19 pandemic.

## 👨‍💻 Author

**Ruthik**

Aspiring Data Analyst

CodeAlpha Internship | Task 2 – Unemployment Analysis with Python