📊 Sales Prediction using Advertising Data

This project uses machine learning to predict product sales based on advertising budgets allocated to **TV**, **Radio**, and **Newspaper** platforms. It applies a **linear regression model** to estimate how different channels impact sales.

🧠 Problem Statement

The goal is to build a regression model that predicts **Sales** based on the amount spent on:

- 📺 TV advertisements
- 📻 Radio advertisements
- 📰 Newspaper advertisements

This type of analysis helps marketing teams allocate their budgets efficiently for maximum return.

📁 Dataset

The dataset used is a classic **Advertising dataset**, which contains 200 observations with the following columns:

| Column     | Description                       |
|------------|-----------------------------------|
| TV         | Advertising budget spent on TV    |
| Radio      | Advertising budget spent on Radio |
| Newspaper  | Advertising budget on Newspaper   |
| Sales      | Product sales (in thousands)      |

📌 File: `Advertising.csv`

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

📈 Visualizations

- **Pairplots** to understand relationships between features
- **Heatmaps** for feature correlation
- **Scatter plots** for actual vs predicted sales
- **Model coefficient table** for feature importance

🔍 Model Used

A **Linear Regression** model from `scikit-learn` is trained to learn the relationship between ad spend and sales. Evaluation is done using:

- R² Score
- Mean Squared Error (MSE)

✅ Results

- TV and Radio spends showed a stronger impact on sales.
- Newspaper spend had the least impact.
- The model performed well with an R² score of around "0.893".


