# Multimodal-Disaster-Event-Identification-from-Social-Media-Posts

Dataset Description

The dataset used in this study, provided by Mouzannar et al., plays a crucial role in the classification of disaster-related image–tweet pairs. It consists of a total of 5,831 multimodal samples, divided into 5,247 training samples and 584 testing samples. These samples are used to develop and evaluate models capable of identifying and categorizing disaster events from social media posts.

A key characteristic of this dataset is its class imbalance, where the distribution of samples across categories is uneven. The Non-Damage (ND) class contains the largest number of samples (2,957), representing posts with no visible damage, whereas the Loss of Life category has the fewest samples (240). In addition to the ND class, the dataset includes five disaster-related categories, each comprising paired images and tweets, making the classification task both realistic and challenging.

Proposed Methodology

The proposed system adopts a multimodal deep learning architecture for disaster classification from social media content, integrating both visual and textual information. The architecture consists of two parallel modules: a visual feature extractor for images and a textual feature extractor for tweets. The complete workflow is described as follows:

Step 1: Input Data Preparation

The dataset is divided into 80% training, 10% validation, and 10% testing subsets. Disaster images and corresponding tweets are processed in batches of 12 samples during training.

Step 2: Image Preprocessing

All images are resized to 228 × 228 × 3 to ensure uniform input dimensions. Pixel values are normalized using predefined mean 
[0.485,0.456,0.406]
[0.485,0.456,0.406] and standard deviation 
[0.229,0.224,0.225]
[0.229,0.224,0.225] values to stabilize training. Data augmentation techniques—including random horizontal flipping, color jittering, and random rotation—are applied to enhance model generalization and robustness to variations in orientation and lighting conditions.

Step 3: Visual Feature Extraction

Visual features are extracted using transfer learning with pretrained CNN models, including ResNet-50, DenseNet-201, and EfficientNetB3.

ResNet-50 mitigates the vanishing gradient problem through residual connections.

DenseNet-201 enhances feature propagation by connecting each layer to all preceding layers, improving parameter efficiency.

EfficientNetB3 employs compound scaling to balance network depth, width, and resolution, achieving superior accuracy with lower computational cost.

Among these models, EfficientNetB3 demonstrated the best performance.

Step 4: Textual Feature Extraction

Textual features are extracted using BERT and XLNet.

BERT leverages bidirectional Transformer encoders to generate contextual word representations and is fine-tuned using the bert-base-uncased model.

XLNet improves upon BERT by using permutation-based autoregressive pretraining to capture bidirectional dependencies.

Step 5: Model Selection

All CNN and language models are trained using identical hyperparameters (batch size = 12, learning rate = 1e-4, up to 77 epochs with early stopping). Model performance is evaluated using training and validation accuracy, and the best-performing models—EfficientNetB3 for images and BERT for text—are selected.

Step 6: Multimodal Fusion and Classification

A late fusion strategy is employed, where visual and textual features are independently extracted and then concatenated to form a shared representation. Both modalities contribute equally through dense layers of 512 hidden nodes, ensuring balanced feature integration before final classification.

Step 7: Model Evaluation

The final multimodal model is evaluated using accuracy, precision, recall, and weighted F1-score. The weighted F1-score is particularly emphasized to account for class imbalance and to assess the model’s overall classification effectiveness.