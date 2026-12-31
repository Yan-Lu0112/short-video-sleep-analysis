# The Relationship Between Short-Video Usage Time and Sleep Quality

## About Me

Hi! I am a freshman student interested in data analysis, daily lifestyle habits, and how short-form video platforms affect our sleep and health.

## My Question

Does the duration of short-video usage before bedtime significantly reduce overall sleep quality?

## My Dataset

The dataset (`bedtime_screentime_sleep_debt.csv`) comes from Kaggle ("Sleep Debt & Screen Time: Late Night Phone Habits") and contains 8,500 records of evening phone habits and sleep metrics, including `sleep_latency_min`, `bedtime_phone_minutes`, `primary_bedtime_app`, and `sleep_debt_category`.

## Python Tools

- Basic Python
- pandas (for loading CSV data and exploring columns)
- matplotlib and seaborn (for creating histograms and count plots)

## Results

First, the distribution of sleep latency (`figure1.png`) shows how many minutes users typically take to fall asleep.

Second, the count plot (`figure2.png`) illustrates the distribution of different sleep debt categories among users.

![Distribution of Sleep Latency](images/figure1.png)

![Prevalence of Sleep Debt Categories](images/figure2.png)

## Code I Can Explain

### 1. Read the Dataset

```python
df = pd.read_csv('/content/bedtime_screentime_sleep_debt.csv')
```

Reads the Kaggle CSV file and stores the dataset in a pandas DataFrame called `df`.

### 2. Create a Histogram

```python
sns.histplot(data=df, x='sleep_latency_min', kde=True)
```

Creates a histogram with a smooth density curve showing the distribution of sleep latency.

### 3. Create a Count Plot

```python
sns.countplot(data=df, x='sleep_debt_category')
```

Creates a bar chart showing the number of users in each sleep debt category.

## How I Used GenAI

I used GenAI to help debug `NameError` issues in Google Colab, export high-resolution figures, and structure my `README.md` file in Markdown format.

Through this interaction, I learned how to save plots with `plt.savefig()` and organize a project repository.

## What I Learned

Through this project, I learned how to analyze a real-world dataset of thousands of records using Python in Google Colab. I also learned how to visualize data distributions and present my work clearly on GitHub.

## Notebook

[My Notebook](notebook/0153B045(7).ipynb)

## Project Demo Video

[Project Demo Video](video/project_demo.mp4)

