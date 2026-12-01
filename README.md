TriAID - Final Ensemble

Overview
--------
This notebook combines our three models into one working prototype. The CV model estimates boredom, engagement, confusion, and frustration from the webcam. The middle model uses these scores to decide whether to check in, and the LLM generates a response based on that decision.

Setup
-----
The notebook was built in Google Colab using Python 3. The main libraries used are NumPy, pandas, matplotlib, tqdm, PyTorch, torchvision, OpenCV 4, scikit-learn, and openai. The saved middle model results were obtained using scikit-learn 1.6.1. Results may vary with other versions.

The live demo requires a webcam, internet access for the tutor and pretrained MobileNetV2 weights if not cached, and an OpenRouter API key. A T4 GPU is recommended if retraining the CV model.

Required Files
--------------
- Final Ensemble notebook
- emotion_ensemble.pt: trained CV ensemble weights

The middle model's 152 labeled records and the tutor prompts are already included in the notebook. The DAiSEE dataset and extracted features are only needed for feature extraction or retraining.

DAiSEE Dataset (Consent Required): https://people.iith.ac.in/vineethnb/resources/daisee/

How to Run
----------
1. Open the Final Ensemble notebook in Google Colab.
2. Upload emotion_ensemble.pt to Google Drive. 
3. Update CKPT and METRICS_FILE in the settings cell to match the file
   locations. The defaults are:
   /content/drive/MyDrive/emotion_ensemble.pt
   /content/drive/MyDrive/triaid_run_stats.json

4. Add the OpenRouter API key to Colab Secrets under OPENROUTER_API_KEY and allow the notebook to access it.
5. Keep DEMO_MODE, RUN_EXTRACTION, and RUN_TRAINING set to False to use the trained CV model.
6. Run the notebook cells in order and allow access to Google Drive when prompted.
7. Run the Final Live Demo cell and allow webcam access. The dashboard displays the emotion scores, intervention decision, and tutor response. A check-in decision is made about every 10 seconds when a face is detected.

8. Press Stop when finished.
