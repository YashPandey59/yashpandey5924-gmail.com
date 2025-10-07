ChatRec — ReadMe

Files:
- ChatRec_Model.ipynb  : Jupyter notebook with preprocessing, training, evaluation, inference
- Report.pdf           : Project report (provide separately, text provided in submission)
- Model.joblib         : After training, joblib pointer to saved model directory (see notebook)
- ReadMe.txt           : This file

How to run:
1. Place `conversationfile.xlsx` or `userA_chats.csv` + `userB_chats.csv` in /Desktop/Dataset or in notebook folder.
2. Open ChatRec_Model.ipynb in Jupyter.
3. Ensure transformers & torch are installed (versions compatible with preloaded weights).
4. Run cells top-to-bottom. Training cell will fine-tune locally.
5. After training, Model.joblib will be created; saved HF model in ./chatrec_t5/best_model

Notes:
- If GPU available, training will use fp16 for speed.
- To load model for inference, see the `load_model_for_inference` and `generate_reply` functions in the notebook.
