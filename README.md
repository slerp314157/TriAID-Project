TriAID - Middle Model
Jayden Allen
CS 3368 - Final Model

About the Model
---------------
This model decides whether TriAID should check in on a student or stay quiet based on four emotion scores: boredom, engagement, confusion, and frustration. I tested plain, quadratic, and rank logistic regression and chose rank logistic as my final model.

Setup
-----
1. Install Python and Jupyter Notebook if they are not installed. I used Python 3.12.10.
2. Open a terminal in the folder containing MiddleModelFINAL.ipynb.
3. Install the required libraries using this command:

   python -m pip install notebook numpy pandas matplotlib scikit-learn ipython jinja2

How to Run
----------
1. Open MiddleModelFINAL.ipynb in Jupyter Notebook.
2. Select the Python kernel and run all cells from top to bottom.
3. The notebook will train and test all three models, print an example prediction, and display the results in tables and a bar graph.

Data
----
The data is already included in the notebook. It contains saved emotion scores and human check-in labels from 152 DAiSEE clips. There are 69 learners, with 68 check-in labels and 84 stay-quiet labels. No separate dataset is needed to run this notebook.

Using the Model
---------------
After running the training cells, use predict_intervention() with
four scores in this order: boredom, engagement, confusion, frustration.

The function returns whether to check in, the intervention level
(0 or 1), and a check-in score. A score of 0.50 or higher means the
model recommends checking in.

Results
-------
The saved results in the notebook show that rank logistic got
92 out of 152 decisions correct (60.5%), which met my 60% goal.
Results may vary with different library versions and between VS Code and Google Colab.
