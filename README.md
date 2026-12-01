# TriAID - AI Tutor Assistant

## What is TriAID?

Our concept is very simple. Students can get lost or confused while studying a subject, but do not ask for help. We thought of creating a system that would be able to step in if a student is having a hard time.

We do this in three parts:

1. Computer Vision (James): Looks at a student's webcam feed and generates emotion scores.
2. Middle Model (Jayden): Takes those scores and determines whether the system should check in with the student.
3. LLM (Brett): Provides assistance based on the decision made by the middle model.

## Team Members

| Name | Part of Project |
| --- | --- |
| James Martin | Computer Vision |
| Jayden Allen | Logistic Regression Middle Model |
| Brett Raheem | Large Language Model |

## How It Works

```text
Student's webcam
       |
       v
Computer Vision (James)
Boredom, engagement, confusion, and frustration scores
       |
       v
Middle Model (Jayden)
Check in or stay quiet
       |
       v
LLM (Brett)
Tutor response
```

We have combined all three parts in our Final Ensemble notebook. The live demo displays the webcam feed, emotion scores, intervention decision, and tutor response. An intervention decision is made approximately every 10 seconds when a face is detected.

## Our Models

### Computer Vision - James

This model supplies the middle model with the four emotion scores.

- Uses OpenCV's Haar cascade for face detection and a pretrained MobileNetV2 for feature extraction.
- Takes 16 evenly spaced frames per training clip and extracts 1,280 features per frame.
- Uses an ensemble of three neural network heads trained with different seeds.
- Uses weighted binary cross-entropy to account for the uneven distribution of ratings and balanced MAE to select the best model weights.
- Tunes the cutoffs for high emotion ratings using F1 on the validation set.
- Reuses the nearest detected face box when possible during extraction and the last detected box during live scoring.

The trained weights and extracted features can be reused without retraining the model. The final presentation reports accuracy around 50-57% and an average MAE of 0.426. One of the main difficulties we ran into was the large number of zero ratings for confusion and frustration in DAiSEE.

### Middle Model - Jayden

The middle model determines whether the student should get a small check-in based on the four emotion scores. The original model used a GRU with 32 hidden units and an extra rule, but was replaced with logistic regression for the final model.

Three approaches were tested:

- Plain logistic: Standardizes the four emotion scores.
- Quadratic logistic: Adds squared values and interactions between the scores.
- Rank logistic: Uses a quantile transformation based on the distribution of each score.

The model was evaluated using four-fold stratified, learner-grouped cross-validation within each of the three score groups. A probability of 0.5 or higher is considered a check-in.

| Model | MiddleModelFINAL.ipynb | Final Ensemble |
| --- | ---: | ---: |
| Plain logistic | 57.2% | 54.6% |
| Quadratic logistic | 54.6% | 55.9% |
| Rank logistic | 60.5% | 62.5% |

The ensemble results were saved using scikit-learn 1.6.1 in Google Colab, running the ensemble model elsewhere may give different results. Rank logistic performed the best in both notebooks and exceeded our original goal of 60% accuracy. Always choosing to stay quiet would give an accuracy of 55.3%.

For the live demo, we average the predicted probabilities from four rank logistic models. The function predict_intervention() takes boredom, engagement, confusion, and frustration (on a scale of 0-3) and returns a dictionary with step_in, intervention_level, and check_in_score. 

### LLM - Brett

The LLM portion of the project handles the assistance given to the student. The tutor uses intervention prompts to determine how much help to give:

- 0: Stay quiet
- 1: Gentle check-in
- 2: Offer a hint
- 3: Offer guided help

The separate LLM work explores Dynamic Learner Modelling. This approach uses an evaluator LLM to identify areas of difficulty and evaluate answers, an exponentially weighted moving average (EWMA) to track the learner, and a tutor LLM to generate responses based on the level and style of assistance needed.

In the Final Ensemble, we use Gemini through OpenRouter. The demo uses a sample Python problem involving a loop that adds up numbers in a list. If the middle model decides to check in, the tutor offers assistance. Otherwise, it generates a short message indicating that the system chose to stay quiet.

## Dataset

We use DAiSEE, which contains student videos labeled for boredom, engagement, confusion, and frustration on a scale of 0-3.

Dataset: https://people.iith.ac.in/vineethnb/resources/daisee/index.html (consent required)

DAiSEE does not tell us whether a tutor should intervene, so we originally watched 274 clips from 69 students and provided our own check-in labels. For the final middle model, we reviewed and consolidated conflicting labels.

| Our label | Original clips | Final clips |
| --- | ---: | ---: |
| Check in | 100 | 68 |
| Stay quiet | 174 | 84 |
| Total | 274 | 152 |

The final 152 records are embedded in the middle model notebooks.

## What Each Person Worked On

**James Martin:**
- Built and tested the computer vision model.
- Worked with the DAiSEE dataset and extracted facial features.
- Implemented the ensemble, weighted loss, balanced MAE, and emotion cutoffs.
- Worked on live webcam scoring and assisted with labeling.

**Jayden Allen:**
- Built and tested the original GRU and the final logistic regression models.
- Watched and labeled DAiSEE clips and reviewed conflicting labels.
- Compared three preprocessing approaches using learner-grouped cross-validation.
- Developed the predict_intervention() function for the ensemble.
- Worked on the middle model's integration and evaluation.

**Brett Raheem:**
- Built and tested the baseline LLM.
- Worked on Dynamic Learner Modelling and the evaluator and tutor prompts.
- Assisted with dataset labeling and created the repository.
- Worked on the tutor portion of the ensemble.

## How to Run

All three models were built using Python 3 in Google Colab. The individual notebooks can be run separately using their respective setup instructions.

### Final Ensemble

1. Open the Final Ensemble notebook in Colab. A T4 GPU is recommended for CV training.
2. Set the paths in the settings cell to the corresponding files. The default locations are:

   | File or directory | Default path |
   | --- | --- |
   | DAiSEE | `/content/drive/MyDrive/DAiSEE` |
   | Extracted features | `/content/drive/MyDrive/daisee_feats` |
   | Model weights | `/content/drive/MyDrive/emotion_ensemble.pt` |
   | Training statistics | `/content/drive/MyDrive/triaid_run_stats.json` |

3. Use scikit-learn 1.6.1 to reproduce the saved ensemble results. Other dependencies include NumPy, pandas, matplotlib, tqdm, PyTorch, torchvision, OpenCV 4, and `openai`.
4. Set `OPENROUTER_API_KEY` in Colab Secrets for the tutor.
5. Keep `DEMO_MODE`, `RUN_EXTRACTION`, and `RUN_TRAINING` set to `False` to load the saved weights.
6. Run the notebook cells in order, ending with the Final Live Demo cell.

To retrain the CV model, set `RUN_TRAINING = True`. Training requires the DAiSEE label CSVs and extracted features. If the features are not available, set `RUN_EXTRACTION = True` and provide the DAiSEE videos as well. The training statistics file is optional. Setting `DEMO_MODE = True` uses an untrained head for testing the pipeline without the saved weights.

The standalone `MiddleModelFINAL.ipynb` contains its own data and does not require the CV weights or tutor API.

## Limitations and Future Work

The CV model's scores are estimates of how a student is feeling, and the middle model was trained on a fairly small dataset. We also have not tested whether the tutor actually improves student learning.

If we continue working on TriAID, we would like to improve the accuracy of our models, collect more intervention data, improve the speed of live predictions, let students enter their own problems in the live demo, and test the system with more students.
