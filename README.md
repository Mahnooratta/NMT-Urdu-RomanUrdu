# NMT-Urdu-RomanUrdu
Neural Machine Translation (Urdu → Roman Urdu) using BILSTM encoder and LST decoder
Objective
This project builds a Neural Machine Translation system that transliterates Urdu text into Roman Urdu using a Sequence-to-Sequence BiLSTM Encoder-Decoder model. The dataset used is Urdu Ghazals Rekhta.

Dataset
Source: Urdu Ghazals Rekhta
We extracted Urdu (source) and Roman Urdu (target) pairs.
Preprocessing included:

Urdu character normalization

Removing punctuation and diacritics

Romanization rules for mapping Urdu → Roman Urdu

Model Architecture
Encoder: BiLSTM (2 layers)
Decoder: LSTM (4 layers)
Embedding size: 512
Hidden size: 512
Dropout: 0.3
Framework: PyTorch

Training and Experiments
Train/Validation/Test split: 50/25/25
Optimizer: Adam
Loss: Cross-Entropy
Experiments with different embedding sizes, hidden dimensions, and dropout values
Teacher forcing with scheduled decay

Evaluation
Metrics: BLEU, Perplexity (PPL), Character Error Rate (CER)
Sample Result:
TEST: loss=2.41 | PPL=11.12 | BLEU=38.25 | CER=0.21

Example translations:
Urdu: زندگی ایک سفر ہے
Predicted Roman Urdu:  zindagi ak safar hai
Ground Truth Roman Urdu: zindagi aik safar hai
