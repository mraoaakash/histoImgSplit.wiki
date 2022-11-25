# Multi Level Pseudo Supervised Semantic Segmentation 
Consists of a two network system that is used to alleviate annotation efforts for multi-cable mask datasets by implementing a method called pseudo-supervision. In this process, a model is trained with a limited dataset that uses Class Activation Mapping as a foundation to generate patch level segmentation masks. This process is streamlined using various procedures such as Progressive Dropout Attention and a classification gate mechanism to generate representative pseudo-masks for a given patch. The above procedure is the first phase, known as the classification phase (of two) in the model. The second phase, called the segmentation phase, involves training a semantic segmentation network using these generates pseudo-masks as supervision. These steps together coin the word "Pseudo-supervision".

Models Used:
- ResNet-38 (Classification Phase)
- DeepLab-V3 (Segmentation Phase)

Dataset Used (Images were of size 224x224):
- LUAD-HistoSeg (Lung Adenocarcinoma Histopathological Segmentation Dataset) with the batch size set to 20
- BCSS-WSSS (Breast Cancer Semantic Segmentation - Weakly Supervised Semantic Segmentation Dataset) with the batch size set to 40

Links:
- [Code](https://github.com/ChuHan89/WSSS-Tissue)
- [Paper](https://www.sciencedirect.com/science/article/pii/S1361841522001347?via%3Dihub)

Metrics Set:
- Random Horizontal and vertical flips were carried out with p=0.5
- During the classification phase, the learning rate was set to 1e-2 with polynomial decay policy
- During the segmentation phase, the number of epochs and the learning rate was set to 20 and 7e-2 respectively
- There was no resolution restrictions to the image during the segmentation phase with several data augmentation process carried out (x-y flips, gaussian blur, and normalisation).

# Feature Pyramid Networks

![fpn](https://user-images.githubusercontent.com/79545481/203040329-962ca971-c52b-4ef0-968d-07714c2a0560.png)

A Feature Pyramid Network, or FPN, is a feature extractor that takes a single-scale image of an arbitrary size as input, and outputs proportionally sized feature maps at multiple levels, in a fully convolutional fashion. This process is independent of the backbone convolutional architectures.

Architecture: The bottom-up pathway is the feedforward computation of the backbone ConvNet, which computes a feature hierarchy consisting of feature maps at several scales with a scaling step of 2. For the feature pyramid, one pyramid level is defined for each stage. The output of the last layer of each stage is used as a reference set of feature maps. For ResNet, we use the feature activations output by each stage’s last residual block. 
* Object Detection Branch: To merge low and high resolution features, the FPN is composed of a bottom-up pathway, a top-down pathway and lateral connections. The concatenated feature maps are then processed by a 3 x 3 convolution to produce the output of each stage. Finally,
each stage of the top-down pathway generates a prediction to detect an object. 
* Semantic Segmentation Branch: For image segmentation, the authors use two multi-layer perceptrons (MLPs) to generate the masks. On top of each level of the feature pyramid, we apply a small 5×5 MLP to predict 14×14 masks and object scores in a fully convolutional fashion. A second MLP of input size 7×7 is used to handle half octaves. The two MLPs play a similar role as anchors in RPN. The architecture is trained end-to-end.  
 
Links:
* [Paper](https://arxiv.org/pdf/1612.03144v2.pdf)
* [Official Code](https://github.com/facebookresearch/Detectron/blob/8170b25b425967f8f1c7d715bea3c5b8d9536cd8/detectron/modeling/FPN.py#L117)
* [Community Code Implementations ](https://paperswithcode.com/method/fpn)


# Mask R-CNN

<p align="center">
<img src="https://miro.medium.com/max/720/1*QaPtdVXIeIdFhbW0Ac7tNA.webp"/></p>
</p>

Mask R-CNN is a 2017/2018 framework built to achieve instance segmentation, a combination of object detection and semantic segmentation. The model detects (a variable number of) objects in an image and generates a high quality segmentation mask for each instance. It's simple to train, flexible, and adds only a small overhead to Faster R-CNN.

Architecture: Uses a modified Faster R-CNN branch for the object detection part of the problem, and Fully Convolution Network (FCN) for semantic segmentation. The two branches work in parallel. 
* Object Detection Branch: The Faster R-CNN approach to bounding-box object recognition in two steps. 
	1. Bounding box regression: extracting RoIs in the image using a separate Region Proposal Network (RPN) that proposes region proposals.
	2. Classification of RoI: determining the class label for each RoI using RoIAlign (an improvement over Faster R-CNN’s RoI Pooling method).
* Semantic Segmentation Branch: Outputs a binary mask for every RoI using pixel-to-pixel alignment using an FCN. This branch doesn’t use the detection information - bounding box or predicted class - to produce the mask since the two branches work in parallel. For a n-class classification problem, n binary masks are produced - one mask for each class. This is the key to good instance segmentation performance. Convolutional layers in the FCN are particularly useful since they retain spatial orientation information of pixels relative to each other, which is crucial to location-specific tasks like mask generation. 

Key points: 
* For each candidate object, Mask R-CNN outputs a class label, a bounding box offset, and an object mask. 
* RoI Align used instead of RoI Pooling to preserve spatial orientation of features without information loss. 
* Class and mask prediction occur **separately**. A mask is predicted for each class, and the model relies solely on the classification branch to predict the category. 
 
Links:
* [Paper](https://arxiv.org/pdf/1703.06870)
* [Official Code](https://github.com/matterport/Mask_RCNN)
* [Community Code Implementations ](https://paperswithcode.com/paper/mask-r-cnn)

 

# U-Net
![Diagram of UNet](https://production-media.paperswithcode.com/methods/Screen_Shot_2020-07-07_at_9.08.00_PM_rpNArED.png)

U-Net is a modified fully Convolutional Neural Network that was introduced for Semantic Segmentation in the medical field (tumour detection). The name of the network comes from the shape of the architecture which forms a 'U'. The architecture is made up of an encoder and a decoder. The encoder extracts features by downsampling the image various times using convolutional layers. The feature vector is then upsampled by decoder using deconvolutional layers. After upsampling, the resulting vector is mapped onto a 1x1 convolutional layer to map it onto a vector which masks the desired classes. Traditional networks at the time upsampled the extracted features directly which often led to loss of clarity in the upsampled picture. UNet solves this problem by implementing shortcut connections between corresponding encoder and decoder blocks. Downsampling occurs at each encoder block and each of these blocks send the features it is processing to the decoder block that is symmetrically opposite to it. This allows the decoder to upsample the images with the help of a 'blueprint', resulting in finer and more accurate results. 

* [Paper](https://arxiv.org/abs/1505.04597v1)
* [Official Code](https://nn.labml.ai/unet/index.html)

# HookNet: Multi - resolution convolution neural networks for semantic segmentation in histopathology whole - slide images  
HookNet is a semantic segmentation model specifically for histopathology whole slide images that was proposed by a paper published in the Medical Image Analysis Journal in 2020. The highlight of this paper is that it combines context and details via multiple branches of encoder-decoder convolutional neural networks. It processes concentric Multi -Field view Multi Resolution (MFMR) patches via multiple branches of encoder-decoder models and combines information from different branches via a “hooking” mechanism. 

The aim of HookNet is to produce semantic segmentation by combining information from 
(1) low-resolution patches with a large field of view, which carry contextual visual information, and 
(2) high-resolution patches with a small field of view, which carry fine-grained visual information. 

For this purpose, we propose HookNet as a model that consists of two encoder-decoder branches, namely a context branch, which extracts features from input patches containing contextual information, and a target branch, which extracts fine-grained details from the highest resolution input patches for the target segmentation. The key idea of this model is that fine-grained and contextual information can be combined by concatenating feature maps across branches, thereby resembling the process pathologist go through when zooming in and out while examining tissue.

<p align="center">
<img src="https://ars.els-cdn.com/content/image/1-s2.0-S1361841520302541-gr3.jpg"/></p>
</p>

Concentric patches with multiple views at multiple resolutions (MFMR patches) are used as input to a dual encoder-decoder model.  Feature maps are down- and up-sampled by a factor 2. In this above example, the feature maps at depth 2 in the decoder part of the context branch comprise the same resolution as the feature maps in the bottleneck of the target branch. To combine contextual information with high-resolution information, feature maps from the context branch were hooked in the target branch before the first decoder layer by cropping and concatenation.

A brief description of the Hooking Mechanism:
The paper proposes to combine, i.e., hook-up information from the context branch into the target branch via the simple concatenation of feature maps extracted from the decoding paths of the two branches. The choice for concatenation as the operation to combine feature maps is based on the success of skip connections in the original U-Net, which are also using concatenation. Moreover, compared with pre-defined hard-coded operations such as activation-wise multiplication or sum of feature maps, concatenation allows the downstream convolutional layer to learn the optimal operation to combine the features during the parameters optimisation procedure.

* [Paper](https://www.sciencedirect.com/science/article/pii/S1361841520302541#bib0013)
* [Official Code](https://github.com/DIAGNijmegen/pathology-hooknet)

# MSAL-Net: Multiscale Attention Learning Network
![image](https://user-images.githubusercontent.com/79530861/203053566-9a50477d-37fb-482c-bf56-794c9c1ff224.png)

Link to code: [https://github.com/haideralimughal/MSAL-Net](https://github.com/haideralimughal/MSAL-Net)

Link to paper: [https://www.biomedcentral.com/epdf/10.1186/s12911-022-01826-5?sharing_token=yjImoZbIY8SbuWfFCyowd2_BpE1tBhCbnbw3BuzI2RP7Kq-BHTi3Mc3Orclr20DMmmRwcBVFHfjNM1kgmw0jTSSBXyFAUFeGO-hlz_r3KaONdqk9ToYMNrhQQWq3XWKHkFI9DMbJpJAST1LFE40MIhYvPxjaH0xertmTX38vlt4%3D](https://www.biomedcentral.com/epdf/10.1186/s12911-022-01826-5?sharing_token=yjImoZbIY8SbuWfFCyowd2_BpE1tBhCbnbw3BuzI2RP7Kq-BHTi3Mc3Orclr20DMmmRwcBVFHfjNM1kgmw0jTSSBXyFAUFeGO-hlz_r3KaONdqk9ToYMNrhQQWq3XWKHkFI9DMbJpJAST1LFE40MIhYvPxjaH0xertmTX38vlt4%3D)

In this paper, a multiscale attention learning network (MSAL-Net) proposes a network, where the dense dilated convolutions block captures more comprehensive nuclei context information, and a newly modified decoder part is introduced, which integrates with efficient channel attention and boundary refinement modules to effectively learn spatial information for better prediction and further refine the nuclei cell of boundaries. Initially, the encoder structure extracted the spatial information from the input of histopathology images, and the DDC block was used to extract high-level feature maps in the middle part of the network. The decoder structure learned spatial information for better prediction and strengthened the nuclei boundaries. 
**Here is the process of how the network (also illustrated in the diagram above):**
1. We employ the residual blocks in the encoder to improve the feature extraction capability of the network.
2. In order to generate more high-level feature maps and reduce the semantic gap between the encoder and decoder, we add a dense dilated convolution (DDC) block in the middle of the network.
3. We present an idea of a novel decoder path that combines with the ECA and BR modules to learn the essential feature map, refine the information of nuclei boundaries, and significantly enhance the network performance for accurate decoding
4. We combine the encoder-decoder architecture with the DDC and ECA + BR modules for nuclei segmentation in histopathology images is present.
5. The experiments have been carried out on the public nuclei histopathology dataset.

**Encoder:**
* Structure: In-Block, 4 Residual-Blocks of Resnet 34, pretrained from ImageNet
* Input: 3 × 512 × 512 with a kernel size of 7 × 7 and stride of 2.


# ZhangNet: WSI Diagnosis

![ZhangNet](https://user-images.githubusercontent.com/67011250/203847460-9fd5a344-d306-4fb1-9485-22650808310b.png)

NOTE: ZhangNet is not the official name of the model. 
The model takes tiled WSIs of H&E stained images as input and outputs general large-scale segmentation of tumour and stromal regions, ROIs and a written diagnoses.
The AI system consists of three main neural networks: the scanner network (s-net), the diagnose network (d-net) and the aggregator network (a-net). In brief, the s-net ingests the WSI as inputs and automatically detects tumour regions in the images. Convolutional neural networks (CNN) was used in the s-net to manage tumor detection and cellular-level characterization. Once the tumour regions were detected, it further segments into ROIs for diagnostics. The d-net takes the ROI from s-net as inputs, and further characterizes by extracting pathological features and showing feature-aware network attention to explain the network for interpretations. The d-net is developed by using fully connected recurrent neural networks (RNN). Finally, the a-net integrates all the characterized features and provides the final diagnosis. The a-net is implemented as a three-layer fully connected neural network that takes the features and predict the final labels.

The s-net will be quite useful for the project as it identifies tumour regions in the images quite well.

* [Paper](https://sci-hub.se/10.1038/s42256-019-0052-1)
* [Code](https://github.com/zizhaozhang/nmi-wsi-diagnosis)

> # DigiPathAI: A generalized Deep Learning framework for WSI Segmentation & Analysis

<p align="center">
<img src="https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41598-021-90444-8/MediaObjects/41598_2021_90444_Fig2_HTML.png?as=webp"/>
</p>

The proposed framework for tissue analysis addresses the following challenges - the large dimensionality of WSIs, insufficient training samples, stain variabilities across labs, and the extraction of _clinically relevant_ features. The framework is a sequence of individual techniques in the preprocessing-training-inference pipeline which together aim to improve efficiency and generalizability. The combination of techniques introduced includes an ensemble segmentation model (consisting of end-to-end trained DenseNet‐121, Inception‐ResNet‐V2, and DeeplabV3Plus networks), division of the WSI into smaller overlapping patches while addressing class imbalances, efficient techniques for inference, and an efficient, patch-based uncertainty estimation framework. 

Framework component specs:
* Ensemble segmentation model: multiple fully convolutional (FCN) architectures, each independently trained on different subsets of the training data; generated the tumour probability map by averaging the posterior probability maps of all the FCNs (image attached)
* Training pipeline: patch extraction - overlapping & oversampling techniques, data augmentation schemes employed
* Inference pipeline: generation of patch coordinate sampling grid from the post-processed tissue mask
* Lymph node metastases classification: classes - isolated tumour cells, micro-metastasis, macro-metastasis; classification based on their tumour size criteria
* Uncertainty estimation: patch-based framework to estimate data and model (parameter) specific uncertainties

Availability:
* The entire framework along with the trained models and the related documentation are made freely available at [GitHub](https://github.com/haranrk/DigiPathAI) and [PyPi](https://pypi.org/project/DigiPathAI/). 
* Datasets used are all public
* [Paper](https://www.nature.com/articles/s41598-021-90444-8)
* [Code](https://github.com/haranrk/DigiPathAI)

# Multi-layer pseudo-supervision for histopathology tissue semantic segmentation using patch-level classification labels
![Graphical Abstract ](https://github.com/ChuHan89/WSSS-Tissue/raw/main/workflow.png)

Tissue-level semantic segmentation is a vital step in computational pathology. Fully-supervised models have already achieved outstanding performance with dense pixel-level annotations. However, drawing such labels on the giga-pixel whole slide images is extremely expensive and time-consuming. In this paper, the authors use only patch-level classification labels to achieve tissue semantic segmentation on histopathology images, finally reducing the annotation efforts. They propose a two-step model including a classification and a segmentation phases. For the classification phase, they propose a CAM-based model (Class Activation Map) to generate pseudo masks by patch-level labels. In the segmentation phase, they achieve tissue semantic segmentation by their propose Multi-Layer Pseudo-Supervision. Several technical novelties have been proposed to reduce the information gap between pixel-level and patch-level annotations. They conduct several experiments to evaluate their proposed model on two datasets. Our proposed model outperforms five state-of-the-art WSSS approaches. By comparing with manual labelling on a randomly sampled 100 patches dataset, patch-level labelling can greatly reduce the annotation time from hours to minutes.

This paper is extremely relevant as they not only do segmentation but specify an approach to resolve possibly our biggest barrier - annotation. 

* [Paper](https://www.sciencedirect.com/science/article/pii/S1361841522001347#bib0013)
* [Code](https://github.com/ChuHan89/WSSS-Tissue)


# HistoSegNet

It is essentially the implementation of SenNet in histopathology. Here, we use the ADP database, with digital pathology patches of different healthy histological tissues with different stains from the same medical institute. These patches are labeled from a hierarchical histological tissue type (HTT) taxonomy. The patches are sized 1088 × 1088 and scanned at 0.25μm/pixel. “Background” for non-tissue regions and “Other” were added as further labels for non-functional tissue regions, totalling to glandular, vascular, background and other. We further separate these 31 tissues into morphological (28 in total, plus “Background”) and functional (3 in total, plus “Background” and “Other”) types. It was found that hand-annotating each patch took about 18.7 minutes for the morphological types and 2.6 minutes for the functional types (Interesting observation). The model uses various methods such as gradient based class activation mapping and implements the used of confidence scores to reinforce parts of the segmentation process

![Screenshot 2022-11-25 at 10 48 40 AM](https://user-images.githubusercontent.com/69803820/203907988-eb592784-3285-4421-b27c-df855d706c13.png)


Four-stage HistoSeg process. A patch is extracted from a WSI (Patches are extracted with 25% overlap) and passed to the first phase:
1. The first phase uses a CNN to predict possible tissue classes
2. The second phase uses a segmentation network to predict possible pixel level activation maps
3. The third phase carried out an adjustment of the activation maps with additional information, obtained from the overlapping patches and then passes this to the fourth phase
4. The Fourth phase is the post processing stage that is involved in stitching up the individual patch level segmentation maps to the slide level.

![Screenshot 2022-11-25 at 11 15 11 AM](https://user-images.githubusercontent.com/69803820/203909408-3823275e-cdcb-41ba-a4b8-f15319735e2b.png)

Resources:
- [Paper](https://openaccess.thecvf.com/content_ICCV_2019/papers/Chan_HistoSegNet_Semantic_Segmentation_of_Histological_Tissue_Type_in_Whole_Slide_ICCV_2019_paper.pdf)
- [code](https://github.com/jyotidabass/Histosegnet-semantic-segmentation-of-histological-tissue-type-WSI)
# Cell-DETR: Attention-Based Transformers for Instance Segmentation of Cells in Microstructures

![image](https://user-images.githubusercontent.com/79530861/203911602-66010faf-7720-409f-921f-81444d2b6044.png)

Paper: [https://arxiv.org/abs/2011.09763](https://arxiv.org/abs/2011.09763)
Code: [https://github.com/ChristophReich1996/Cell-DETR](https://github.com/ChristophReich1996/Cell-DETR)

* The proposed Cell-DETR models, A and B, are based on the DETR panoptic segmentation architecture [8]. We adapted the architecture for non-overlapping instance segmentation and reduced it in size for faster inference. The main differences between DETR and our variants Cell-DETR A and B are summarised in the table below. The Cell-DETR variants have approximately one order of magnitude less parameters than the original (∼ 40 × 10^6) reduced to ∼ 5 × 10^6 parameters).
![image](https://user-images.githubusercontent.com/79530861/203913082-961757a0-6d7a-4036-a3b5-9f24552ecb2c.png)
* Architecture of the end-to-end instance segmentation network, with brightfield specimen image input and an instance segmentation prediction as output. The backbone CNN encoder extracts image features that then feed into both the transformer encoder-decoder for class and bounding box prediction, as well as to the CNN decoder for segmentation. The transformer encoded features, as well as the transformer decoded features, are feed into a multi-head-attention module and together with the image features from the CNN backbone feed into the CNN decoder for segmentation. Skip connections additionally bridge between the backbone CNN encoder and the CNN decoder. Input and output resolution is 128 × 128 pixels.
* The CNN encoder extracts image features of the brightfield specimen image input. It is based on four ResNet-like blocks with 64, 128, 256 and 256 convolutional filters. After each block a 2 × 2 average pooling layer is utilised to downsample the intermediate feature maps. The Cell-DETR variants employ different activations and convolutions.






