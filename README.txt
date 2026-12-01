  README

--CV MODEL--

To run: open the notebook in Colab w/ the T4 GPU selected and set DEMO_MODE = True -> allows testing without DAiSEE, for full use, download DAiSEE (info down below), upload the complete or partial set to your Drive, and run through the code cells. IMPORTANT: if run with DEMO_MODE = False, Colab will prompt you to connect your Google Drive to search for DAiSEE

To run extraction: Set RUN_EXTRACTIO = TRUE -> will extract facial features from the DAiSEE set in your Drive (may take a few hours)

To run CNN training: Set RUN_TRAINING = TRUE -> will train model on extracted facial features (may take up to an hour)

(may have to set CAMERA_INDEX = 1 if you have more than one camera connected, whichever index matches your webcam)

The notebook has extra markdown cells for further clarification.

Per Our GitHub:
--All models were built using Python 3 and can be run in Google Colab. Open the preferred model notebook in Colab (you can find the models on their respected branch), upload the required DAiSEE dataset and observer_annotations.csv file to Google Drive, and make sure the file paths match your folders. Once everything is set up, run the notebook cells in order to train and test the model and view the results.--