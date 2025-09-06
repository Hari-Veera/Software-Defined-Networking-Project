
<h2>Intrusion and Vulnerability Detection in Software-Defined Networks (SDN)</h2>
This project focuses on intrusion and vulnerability detection in Software-Defined Networks (SDN) using deep learning and hybrid models. The goal is to detect both whether an incoming network packet is malicious or benign (binary classification), and if malicious, classify the specific type of attack (multiclass classification).

We used a custom-labeled SDN dataset with approximately <strong>7 lakh training samples</strong> and <strong>5 lakh testing samples</strong>, containing <strong>15 distinct attack classes</strong> plus benign traffic.

All samples are numeric feature vectors with labels.

<br> <h3>Two-Way Logical Classification</h3>
The classification system is designed with a two-phase logical structure:

<ul> <li><strong>Phase 1:</strong> Classify each sample as <code>BENIGN</code> or <code>ATTACK</code> using a binary classifier.</li> <li><strong>Phase 2:</strong> If predicted as <code>ATTACK</code>, pass the sample to a second classifier to detect the specific <strong>attack type</strong> (multiclass classification).</li> </ul>
This design reduces false positives and avoids wasting resources on benign traffic.

<br> <h3> Data Preprocessing</h3> <ul> <li>Removed duplicate rows</li> <li>Replaced <code>NaN</code>, <code>inf</code>, and <code>-inf</code> with mean values</li> <li>Used <code>VarianceThreshold</code> to eliminate low-variance features (threshold = 0.01)</li> <li>Scaled features using <code>MinMaxScaler</code></li> <li>For binary tasks, encoded label: <strong>0 = BENIGN</strong>, <strong>1 = ATTACK</strong></li> <li>For multiclass, used <code>LabelEncoder</code> + one-hot encoding</li> </ul>
To handle class imbalance, GAN-based and Diffusion-based synthetic data generation techniques were used:

<ul> <li><strong>GAN (Generative Adversarial Network):</strong> Used to generate realistic samples for underrepresented attack classes.</li> <li><strong>Diffusion Models:</strong> Used as a complementary augmentation strategy for better distribution matching.</li> </ul>
These methods replaced traditional techniques like SMOTE and ensured the minority classes had enough representation for effective learning.

<br> <h3> CNN-LSTM Model</h3>
The CNN-LSTM model combines:

<ul> <li><strong>CNN</strong> for extracting spatial patterns from input vectors</li> <li><strong>LSTM</strong> for capturing temporal dependencies</li> </ul>
The CNN blocks help identify structure in high-dimensional inputs, while the LSTM layers track sequence-like behavior across flows. For binary classification, a sigmoid activation is used in the final layer, and for multiclass, a softmax is used.

<br> <h3> BiLSTM Model</h3>
The BiLSTM (Bidirectional LSTM) model uses LSTM cells in both forward and backward directions. This helps capture context from both past and future feature patterns.

Regularization is done using Dropout and BatchNormalization, with a final Dense layer for classification.

<br> <h3> MLP + XGBoost Hybrid Model</h3>
This hybrid model merges:

<ul> <li><strong>MLP (Multi-Layer Perceptron)</strong> for feature extraction</li> <li><strong>XGBoost</strong> for final classification</li> </ul>
The MLP is trained using dense layers with dropout, and we extract embeddings from the second-last layer.

These embeddings are passed into an XGBoost classifier.

For binary tasks: XGBoost uses <code>binary:logistic</code>

For multiclass: XGBoost uses <code>multi:softprob</code> with softmax output.

This combination brings together the representation learning power of deep networks and the precision of gradient boosting.

<br> <h3> K-Fold Cross Validation</h3>
To ensure robustness and avoid overfitting:

<ul> <li><strong>Stratified K-Fold Cross Validation</strong> is used</li> <li><strong>3 folds</strong> for binary classification and <strong>2 folds</strong> for multiclass</li> </ul>
In each fold:

<ul> <li>Train the MLP and extract embeddings</li> <li>Train XGBoost using these embeddings</li> <li>Evaluate using detailed metrics</li> </ul>
To prevent overfitting and unnecessary training, <strong>EarlyStopping</strong> was integrated:

<ul> <li>Monitored validation loss</li> <li>Training stopped when no improvement was seen after several epochs</li> <li>Best model weights restored</li> </ul>
This enhanced training efficiency and model generalization.

<br> <h3> Model Evaluation</h3>
All models are evaluated using:

<ul> <li><strong>Accuracy</strong></li> <li><strong>Precision</strong></li> <li><strong>Recall</strong></li> <li><strong>F1-Score</strong></li> <li><strong>ROC-AUC</strong> (for binary)</li> <li><strong>Confusion Matrix</strong></li> </ul>
Heatmaps are used for confusion matrix visualization

ROC Curves are plotted for both binary and multiclass predictions

All metrics are logged to 6-decimal precision

This helps detect underperformance in specific attack classes.

<br> <h3> Results Summary</h3>
For binary classification:

<ul> <li><strong>CNN-LSTM:</strong> 99.26% accuracy</li> <li><strong>MLP + XGBoost:</strong> 98.70% accuracy</li> <li><strong>BiLSTM:</strong> 95.15% accuracy</li> </ul>
For multiclass classification:

<ul> <li>All models scored F1 > 99% on common attacks like DDoS, PortScan</li> <li><strong>MLP-XGBoost</strong> performed better on rare classes like <code>Web Attack – Brute Force</code></li> </ul>
These evaluations show the generalization power of hybrid models, especially the MLP + XGBoost pipeline.

<br> <h3>📈 Visual Comparisons</h3>
Performance metrics are visualized using:

<ul> <li><strong>Bar graphs</strong> comparing Accuracy, Precision, Recall, F1 for all models</li> <li><strong>Per-class F1-score comparisons</strong> for each attack type</li> </ul>
This helps identify which models perform best on difficult attack classes.

<br> <h3> Two-Phase Logic Explained</h3>
This project uses two-phase classification logic for real-world efficiency:

<ol> <li>First, a binary model checks if input is <code>BENIGN</code> or <code>ATTACK</code>.</li> <li>If <code>ATTACK</code>, a second model classifies the exact attack type.</li> </ol>
This design mimics production-grade IDS (Intrusion Detection Systems) that avoid deeper analysis unless necessary. It saves time, reduces computation, and improves false-positive handling.

<br> <h3> Final Remarks</h3>
This project demonstrates how combining different models like CNN-LSTM, BiLSTM, and MLP + XGBoost can create robust, interpretable, and scalable systems for network intrusion detection in SDN environments.

MLP-XGBoost showed high performance on rare attack types.

CNN-LSTM delivered the best results for overall accuracy.

BiLSTM handled long-term dependencies efficiently.

GAN and Diffusion-based augmentation improved performance on imbalanced classes.

EarlyStopping ensured optimal training convergence

<h3>📁 Dataset Access</h3>

<p>The datasets used for training and testing in this project are hosted on Google Drive. You can download them using the links below:</p>

<ul>
  <li>🔹 <strong>Train Dataset</strong>: <a href="https://drive.google.com/file/d/1XWk9cu0ImQmTHdh1GbyJ6aSwGzmf7y8q/view?usp=sharing" target="_blank">Download from Google Drive</a></li>
  <li>🔹 <strong>Test Dataset</strong>: <a href="https://drive.google.com/file/d/1CnZ4egKOHSu1NwrZKHZocKbP3rfsK1Iu/view?usp=sharing" target="_blank">Download from Google Drive</a></li>
</ul>

<p><strong>⚠️ Note:</strong> Make sure you're logged into a Google account to access the files. If access is restricted, request access from the file owner.</p>


