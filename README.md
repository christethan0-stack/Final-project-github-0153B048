# The Relationship Between Doomscrolling and Study Focus

## 1. About Me

I am a student interested in learning how technology and digital habits
affect students' daily lives and academic performance. I am interested
in using Python and data analysis to understand real-world problems.

## 2. My Question

**Is there a relationship between social media usage and students'
ability to concentrate while studying?**

## 3. My Dataset

-   **Dataset name:** Student Productivity & Digital Distraction Dataset
-   **Number of records:** 20,000

This dataset contains information about students' productivity and
digital habits, including social media usage and focus scores. It is
used to explore whether spending more time on social media is associated
with changes in students' concentration levels.

### Research Assumption

Although the dataset mainly measures social media usage hours rather
than doomscrolling directly, I use social media usage duration as an
assumption or indicator of doomscrolling behavior. Higher social media
usage may reflect more time spent scrolling through social media
content. However, not all social media usage is necessarily
doomscrolling.

## 4. Python Tools

-   **Python:** Main programming language.
-   **Pandas:** Used to read, organize, and analyze the dataset.
-   **Matplotlib:** Used to create graphs and visualize the results.
-   **Google Colab:** Used to write and run Python code.

## 5. Results

Two figures were created to explore the relationship between digital
habits and focus scores.

### Figure 1. Social Media Usage and Study Focus

![Scatter plot showing social media hours and focus
scores](assets/figure_1.png)

### Figure 2. Average Focus Score by Social Media Usage

![Bar chart showing average focus scores across social media usage
groups](assets/figure_2.png)

The results suggest that digital habits may be related to students'
focus levels. However, the differences between groups are relatively
small, and the results do not prove that social media usage directly
causes changes in concentration.

## 6. Code I Can Explain

### Code 1: Reading the Dataset

``` python
pd.read_csv()
```

This function reads the CSV file and stores the data in a pandas
DataFrame.

### Code 2: Calculating Average Scores

``` python
groupby()
mean()
```

These functions group the data and calculate the average focus score for
each group.

### Code 3: Creating Graphs

``` python
matplotlib.pyplot
```

This library is used to create graphs and visualize the relationship
between variables.

## 7. How I Used GenAI

I used several AI tools, such as ChatGPT, Gemini, and Claude, to help
understand Python code, solve coding problems, organize the data
analysis, and interpret the graphs. This helped me understand how to use
Python for data analysis.

## 8. What I Learned

Through this project, I learned how to use Python, pandas, and
matplotlib to analyze data and create visualizations. I also learned
that data analysis can help us understand real-world problems, but we
must interpret the results carefully.

## 9. Notebook

[Open the Google Colab
notebook](https://drive.google.com/file/d/1unp0IxlJSOwKA_LhoB4sAr_sD4pBHjPy/view?usp=sharing)

## 10. Project Demo Video

*Add your project demo video link here.*

------------------------------------------------------------------------

*This project explores an association between social media usage and
study focus. It does not establish a direct causal relationship.*
