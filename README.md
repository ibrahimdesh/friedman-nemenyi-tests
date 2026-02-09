# PROJECT: Evaluation of Classification Algorithms for Spam Detection using Friedman and Nemenyi Tests  
# AUTHOR: Ibrahim Dodo
# DATE: Dec 12, 2025


# DESCRIPTION
———————————————————————————————————————————————-
This project conducts a rigorous comparative analysis of three supervised machine learning algorithms (Naïve Bayes, Decision Trees, and k-Nearest Neighbors) on the task of binary spam classification. Using the UCI Spambase dataset, the study evaluates performance across three dimensions:

	i.	Predictive Accuracy (Correctness of classification)
	ii.	F-Measure (Balance between Precision and Recall for spam detection)
	iii.	Computational Efficiency (Training runtime)

Key Methodology:
	⁃	Evaluation Strategy: Stratified 10-Fold Cross-Validation to ensure robust and unbiased performance estimates.
	⁃	Statistical Testing: To move beyond simple mean comparisons, the project implements non-parametric statistical significance tests—specifically the Friedman Test and the Nemenyi Post-Hoc Test.
	⁃	Implementation Constraint: In strict adherence to assignment requirements, all statistical tests are implemented manually using raw mathematical formulas (Flach, 2012) rather than relying on pre-built statistical libraries.

Classifiers Evaluated:
	⁃	Naïve Bayes (GaussianNB): Chosen as a probabilistic baseline.
	⁃	Decision Tree (CART): Selected for interpretability and non-linear modeling.
	⁃	k-Nearest Neighbors (k-NN, k=5): Selected as a representative instance-based learner.

# FILES INCLUDED
———————————————————————————————————————————————-
	i.	project.ipynb      - The Jupyter Notebook containing all code.
	ii.	spambase.csv           - The dataset file (Required).
	iii.	README.txt             - This instruction file.

# PREREQUISITES
———————————————————————————————————————————————-
	⁃	To run this code, you need:
	⁃	Python 3.x
	⁃	Jupyter Notebook
	⁃	Libraries: pandas, numpy, scikit-learn, scipy

# INSTALLATION
———————————————————————————————————————————————-
If you are missing any libraries, run:

    pip install pandas numpy scikit-learn scipy notebook

# HOW TO RUN THE CODE
———————————————————————————————————————————————-
Step 1: Unzip the project folder.
Step 2: Ensure ‘spambase.csv' is in the same folder as the Python script. If it isn’t, download from this website:  https://archive.ics.uci.edu/dataset/94/spambase
Step 3: Open the assignment2.ipynb python script in your editor (VS Code, Jupyter, etc.).
Step 4: IMPORTANT - Update the 'file_path' variable near the top of the script 
        to match the location of the CSV file on your computer.
        
        Example:
        file_path = “C:/Users/YourName/Documents/spambase.csv"

Step 5: Run the script.

# OUTPUT
———————————————————————————————————————————————-
- TABLE 1: Shows the accuracy of every algorithm for each of the 10 folds.
- ADDITIONAL METRICS: Shows average Training Time and Macro F1-Score.
- FRIEDMAN TEST: Prints the calculated Chi-Square and Iman-Davenport statistics.
- NEMENYI TEST: Prints pairwise comparisons. "True" means the difference 
  is statistically significant.

# OUTPUT
———————————————————————————————————————————————-
- The Friedman and Nemenyi tests are implemented manually using formulas from Flach (2012) to comply with the assignment rule banning direct statistical API calls.

# Report
[Report](https://drive.google.com/file/d/1ShjF2XV-JLsyl5tJKueAJ_zI0DF51j9h/view?usp=share_link)
