> # Multi Level Pseudo Supervised Semantic Segmentation 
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

# Mask R-CNN

![Mask R-CNN Pipeline](https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.mdpi.com%2F1424-8220%2F20%2F4%2F1010%2Fhtm&psig=AOvVaw1kzGWOe4MszAFBUDADAYjj&ust=1669072222506000&source=images&cd=vfe&ved=0CBAQjRxqFwoTCJjLj9rwvfsCFQAAAAAdAAAAABAE)

Mask R-CNN is a 2017/2018 model built to achieve instance segmentation, a combination of object detection and semantic segmentation. The model detects (a variable number of) objects in an image and generates a high quality segmentation mask for each instance. It's simple to train, flexible, and adds only a small overhead to Faster R-CNN.

Architecture: Uses a modified Faster R-CNN branch for the object detection part of the problem, and Fully Convolution Network (FCN) for semantic segmentation. The two branches work in parallel. 

* Object Detection Branch: The Faster R-CNN approach to bounding-box object recognition in two steps. 
	1. Bounding box regression: extracting RoIs in the image using a separate Region Proposal Network (RPN) that proposes region proposals.
	2. Classification of RoI: determining the class label for each RoI using RoIAlign (an improvement over Faster R-CNN’s RoI Pooling method).
* Semantic Segmentation Branch: Outputs a binary mask for every RoI using pixel-to-pixel alignment using an FCN. This branch doesn’t use the detection information - bounding box or predicted class - to produce the mask since the two branches work in parallel. For a n-class classification problem, n binary masks are produced - one mask for each class. This is the key to good instance segmentation performance. Convolutional layers in the FCN are particularly useful since they retain spatial orientation information of pixels relative to each other, which is crucial to location-specific tasks like mask generation. 

Key points: 
* For each candidate object, Mask R-CNN outputs a class label, a bounding box offset, and an object mask. 
* RoI Align used instead of RoI Pooling to preserve spatial orientation of features without information loss. 
* Class and mask prediction occur **separately**. A mask is predicted for each class, and the model relies solely on the classification branch to predict the category. 
 
* [Paper](https://arxiv.org/pdf/1703.06870)
* [Official Code](https://github.com/matterport/Mask_RCNN)
* [Community Code Implementations ](https://paperswithcode.com/paper/mask-r-cnn)

 

# U-Net
![Diagram of UNet](https://production-media.paperswithcode.com/methods/Screen_Shot_2020-07-07_at_9.08.00_PM_rpNArED.png)

U-Net is a modified fully Convolutional Neural Network that was introduced for Semantic Segmentation in the medical field (tumour detection). The name of the network comes from the shape of the architecture which forms a 'U'. The architecture is made up of an encoder and a decoder. The encoder extracts features by downsampling the image various times using convolutional layers. The feature vector is then upsampled by decoder using deconvolutional layers. After upsampling, the resulting vector is mapped onto a 1x1 convolutional layer to map it onto a vector which masks the desired classes. Traditional networks at the time upsampled the extracted features directly which often led to loss of clarity in the upsampled picture. UNet solves this problem by implementing shortcut connections between corresponding encoder and decoder blocks. Downsampling occurs at each encoder block and each of these blocks send the features it is processing to the decoder block that is symmetrically opposite to it. This allows the decoder to upsample the images with the help of a 'blueprint', resulting in finer and more accurate results. 

Paper: https://arxiv.org/abs/1505.04597v1