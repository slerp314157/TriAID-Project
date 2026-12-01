CONTENTS
docs: a folder of .txt files which the notebook will need to access for RAG. 
sources.txt: links to where the information in each file in docs came from. 
Dynamic_Learner_Modelling_System.ipynb: the notebook itself to be opened in Google Colab. 


Executing this script has been made as simple as I can feasibly make it. 
1. Open the notebook in Google Colab and ensure you are signed into your Google account.
2. Add a valid OpenAI API key to Google Colab Secrets. The program requires an API key to access the LLM.
3. Add the docs folder to your google drive and modify the FOLDER_PATH variable under LLM and Extras Blob to match its location. 
4. Run all cells in order. This will install the required libraries and initialized the variables.
5. When prompted, allow the notebook to  access your Google Drive. This is required to save the AI conversation as a CSV file.
6. Once all cells have executed, the chat prompt will appear at the bottom of the notebook and your window will be centered on it. You may now interact with the system. 
7. The conversation history is saved as a CSV file to Google Drive once the conversation is terminated by any means. 

Troubleshooting:
There is an issue where if you refresh Google Collab's runtime, there is an API issue: 
"NameError: name 'generate_response' is not defined."

If this occurs, try using a different API key or rerunning cells, particularly those relevant to the LLM and response generation. If it persists, restart the runtime and run all cells once more. This issue was *not* consistent across systems. 


Side Note: This notebook combines several algorithmic steps that were originally developed in seperate notebooks, so code organisation may be mildly inconsistent. Although it will not break anything, it is recommended you run cells strictly in order. 