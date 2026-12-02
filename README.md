# CS5720-home-Assignment-5
Student Name: [Navjot kaur]

Student ID: [700774749]

1). GPT (Generative Pre-Trained Transformer)

(a) What is the primary purpose of the GPT model, and how does it generate text?

GPT is a generative language model designed to produce human-like text. It generates text by predicting the next most likely word (or token) in a sequence based on the context provided by previous words.

(b) Explain how pretraining and fine-tuning are used in GPT.

Pretraining: GPT is trained on large amounts of unlabeled text to learn grammar, facts, language structure, and contextual relationships.
Fine-tuning: The pretrained model is further trained on a specific dataset or task, allowing it to specialize in applications such as question answering, summarization, or sentiment analysis.

2) . BERT (Bidirectional Encoder Representations from Transformers)

(a) What is the primary purpose of the BERT model, and how is it different from GPT?

BERT is designed primarily for language understanding tasks such as classification, question answering, and named entity recognition. Unlike GPT, which reads text left-to-right to generate text, BERT uses bidirectional context and considers both the left and right surrounding words simultaneously.

(b) Describe two tasks used during BERT pretraining and explain their purposes.

Masked Language Modeling (MLM): Random words are masked, and BERT predicts the missing words. This helps it learn contextual relationships.
Next Sentence Prediction (NSP): BERT predicts whether one sentence follows another, helping it understand relationships between sentences.

3). Vision Transformer (ViT)

(a) What is the Vision Transformer (ViT), and how is it used for image classification?

Vision Transformer (ViT) applies the Transformer architecture to images. An image is divided into small patches, which are treated as tokens. The Transformer processes these tokens and learns relationships among image regions to classify the image.

(b) Explain how a pretrained ViT model can be adapted to a new image classification task.

A pretrained ViT can be adapted through transfer learning by replacing the classification head with a new one matching the target classes and then fine-tuning the model using the new dataset.

4). Transfer Learning Fundamentals

(a) Define transfer learning and explain why it is useful when labeled training data is limited.

Transfer learning is the process of reusing knowledge learned from one task or dataset to improve performance on a related task. It is useful when labeled data is limited because the model already contains useful feature representations learned from large datasets.

(b) Identify two key challenges of transfer learning and briefly explain them.

Negative Transfer: Performance may decrease if the source and target tasks are too different.
Domain Shift: Differences between the source and target data distributions may reduce effectiveness.

5). Self-Supervised Learning and Autoencoders

(a) What is self-supervised learning, and how does it differ from supervised learning?

Self-supervised learning creates labels automatically from the data itself and learns representations without manual annotation. In contrast, supervised learning requires human-provided labels for every training example.

(b) Describe the roles of the encoder and decoder in an autoencoder.

Encoder: Compresses the input into a lower-dimensional latent representation.
Decoder: Reconstructs the original input from the latent representation.

6). Generative Adversarial Networks (GANs)

(a) What are the two main components of a GAN, and what does each component do?

Generator: Creates synthetic data samples.
Discriminator: Determines whether samples are real or generated.

(b) Explain how adversarial training helps the generator produce more realistic images.

The generator and discriminator compete against each other. As the discriminator becomes better at detecting fake images, the generator improves its outputs to fool the discriminator, resulting in increasingly realistic images.

7). Few-Shot and Zero-Shot Learning

(a) What is the difference between few-shot learning and zero-shot learning?

Few-shot learning: Learns new classes using only a few labeled examples.
Zero-shot learning: Recognizes classes that were never seen during training by using semantic information or text descriptions.

(b) Explain how CLIP uses image and text representations to perform zero-shot image classification.

CLIP encodes images and text descriptions into a shared embedding space. During prediction, the model compares image embeddings with text embeddings and selects the label whose text representation is most similar to the image representation.

8). Bias and Discrimination in AI

(a) Describe one example of AI discrimination discussed in Chapter 12.

One example is Amazon's experimental recruiting system, which learned biased hiring patterns from historical résumé data and disadvantaged some female applicants.

(b) Explain how biased training data can lead to unfair predictions.

Machine learning models learn patterns from training data. If the data contains historical or societal biases, the model may learn and reproduce those biases, leading to unfair treatment of certain groups.

9). Fairness, Accountability, and Transparency (FAT)

(a) Define fairness, accountability, and transparency in responsible deep learning.

Fairness: AI systems should treat individuals and groups equitably without unjust discrimination.
Accountability: Organizations and developers are responsible for AI decisions and outcomes.
Transparency: AI systems should be understandable, and their decision-making processes should be explainable.

(b) Describe two approaches to reducing bias or improving fairness in machine learning models.

Pre-processing: Balance or reweight training data to reduce dataset bias before training.
In-processing: Add fairness constraints or penalties during training so the model optimizes for both accuracy and fairness.
