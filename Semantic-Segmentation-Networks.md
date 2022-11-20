# Gated-SCNN
Content on the given network to be appended here

# Multi Level Pseudo Supervised Semantic Segmentation 
Consists of a two network system that is used to alleviate annotation efforts for multi-cable mask datasets by implementing a method called pseudo-supervision. In this process, a model is trained with a limited dataset that uses Class Activation Mapping as a foundation to generate patch level segmentation masks. This process is streamlined using various procedures such as Progressive Dropout Attention and a classification gate mechanism to generate representative pseudo-masks for a given patch. The above procedure is the first phase, known as the classification phase (of two) in the model. The second phase, called the segmentation phase, involves training a semantic segmentation network using these generates pseudo-masks as supervision. These steps together coin the word "Pseudo-supervision".

Models Used:
- ResNet-38 (Classification Phase)
- DeepLab-V3 (Segmentation Phase)

Dataset Used (Images were of size 224x224):
- LUAD-HistoSeg (Lung Adenocarcinoma Histopathological Segmentation Dataset) with the batch size set to 20
- BCSS-WSSS (Breast Cancer Semantic Segmentation - Weakly Supervised Semantic Segmentation Dataset) with the batch size set to 40

Links:
- Code: https://github.com/ChuHan89/WSSS-Tissue
- Paper: https://www.sciencedirect.com/science/article/pii/S1361841522001347?via%3Dihub

Metrics Set:
- Random Horizontal and vertical flips were carried out with p=0.5
- During the classification phase, the learning rate was set to 1e-2 with polynomial decay policy
- During the segmentation phase, the number of epochs and the learning rate was set to 20 and 7e-2 respectively
- There was no resolution restrictions to the image during the segmentation phase with several data augmentation process carried out (x-y flips, gaussian blur, and normalisation).

# Feature Pyramid Networks