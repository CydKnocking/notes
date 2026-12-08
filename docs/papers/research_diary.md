---
password: password
---

# Research diary

## 2024

### 0704

- 用stable diffusion做finetune，可以用低开销和不多的数据集做finetune。

- 做depth的：Repurposing Diffusion-Based Image Generators for Monocular Depth Estimation (CVPR 2024)，可以从里面借鉴conditional的用法，以及如何把depth image转换到适合diffusion的框架；做dense matching的：DIFFUSION MODEL FOR DENSE MATCHING (ICLR 2024)，他用两张图的global cost作为condition，但是框架设计上还是有点暴力。

### 0705

- DOT（Matching 2D Images in 3D: Metric Relative Pose from Metric Correspondences）为啥比RAFT和CoTracker效果还好？DOT的实验设计和故事是怎么讲的，值得看一看。

### 0706

- 用covariance建模point tracks之间的关联性？
  
  三个好处：鲁棒（从图像中对点做track，学的是$\delta I$；而学习track之间的covariance，学的是$\delta I$整体的分布特性）；高效（减轻数据冗余和学习负担，可以用少量的稳定的点，表达整张图里其他点的运动趋势，同时也可以表达相机的运动趋势）；可以做预测（学到的covariance可以用作预测point在下一帧里的移动）
  
  数学方法上参考Learning a Depth Covariance Function，看看他怎么进行的随机过程建模
  
  坏处：那这样就要讲point track的故事了？不管是point tracking还是optical flow，都非常关注动态物体。那要做动态物体？

- 考虑用covariance function做optical flow？还是做keypoint matching？

- Image encoder可以考虑用预训练的DIVOv2。

- 如果做covariance function+optical flow，那难点就在于：depth covariance function是用的UNet cnn网络，RAFT用的是GRU，这个怎么调通。

### 0708

- dust3r：能否做到online，能否做到sparse

### 0729

- rotation-invariant PPF (RIGA: Rotation-Invariant and Globally-Aware Descriptors for Point Cloud Registration sec3.2).

### 0731

- SuperPoint + Co-Tracker + COTR ?

### 0810

- COTR takes too much time... Consider using LoFTR/LightGlue?

### 0824

ECCV24 相关的论文

- Grounding Image Matching in 3D with MASt3R (NAVER LABS Europe)
- **Learning to Make Keypoints Sub-Pixel Accurate** (Marc Pollefeys Group)
- X-Pose: Detecting Any Keypoints
- SRPose: Two-view Relative Pose Estimation with Sparse Keypoints


## 2025

### 0110

从Scholar Inbox上找了2024的和VO相关的文章。简单做个笔记。

- [MambaVO: Deep Visual Odometry Based on Sequential Matching Refinement and Training Smoothing](https://arxiv.org/pdf/2412.20082)<br>
  用manba做VO，有纯VO版和加了回环的两个版本。用Mamba加强matching，做更好的初始化。
- [RoMeO: Robust Metric Visual Odometry](https://arxiv.org/pdf/2412.11530)<br>
  DPVO加了metric，主要是用了带metric的预训练网络来估计depth。
- [**Leveraging Consistent Spatio-Temporal Correspondence for Robust Visual Odometry**](https://arxiv.org/pdf/2412.16923)<br>
  在droid-vo上加了时序连续性，用depthanything v2加入了空间约束。
- [KeyGS: A Keyframe-Centric Gaussian Splatting Method for Monocular Image Sequences](https://arxiv.org/pdf/2412.20767)<br>
  在video上做，SfM+3dgs，并同时优化相机位姿和地图。
- [SCENES: Subpixel Correspondence Estimation With Epipolar Supervision](https://arxiv.org/pdf/2401.10886)<br>
  matching的模型在新的数据集上做finetune，只需要pose提供epipolar line，loss指导匹配的点朝epipolar line靠近就行。
- [YOLOPoint: Joint Keypoint and Object Detection](https://arxiv.org/pdf/2402.03989)<br>
  把YOLOv5和SuperPoint网络结合，可以实时的同时检测keypoints和objects（low-level和high-level特征）
- [Incorporating Point Uncertainty in Radar SLAM](https://arxiv.org/pdf/2402.16082)<br>
- [VOOM: Robust Visual Object Odometry and Mapping using Hierarchical Landmarks](https://arxiv.org/pdf/2402.13609)<br>
  视觉-物体slam，用了high-level objects和low-level points作为多层次的landmarks。
- [Compact 3D Gaussian Splatting for Dense Visual SLAM](https://arxiv.org/pdf/2403.11247)<br>
  RGBD+3dgs SLAM。
- [CodedVO: Coded Visual Odometry](https://arxiv.org/pdf/2407.18240)<br>
  发表在RAL。用了特殊的光学元件把带scale的深度信息给编码到image中。
- [SCIPaD: Incorporating Spatial Clues into Unsupervised Pose-Depth Joint Learning](https://arxiv.org/pdf/2407.05283)<br>
  非监督学depth和pose，为了解决动态物体，用了带confidence的optical flow作引导。
- [Self-supervised Pretraining and Finetuning for Monocular Depth and Visual Odometry](https://arxiv.org/pdf/2406.11019)<br>
  自监督学depth和pose，用了在cross-view completion objective上学习的pretrained的模型，再finetune到无标注的数据上。
- [Self-Supervised Geometry-Guided Initialization for Robust Monocular Visual Odometry](https://arxiv.org/pdf/2406.00929)<br>
  自监督VO，主要解决自动驾驶场景（driod-slam表现很差）的动态物体、高速行驶、急转弯等表现不好的问题。用了个frozen large-scale pre-trained单目深度估计的网络，来初始化BA的深度。
- [TAMBRIDGE: Bridging Frame-Centered Tracking and 3D Gaussian Splatting for Enhanced SLAM](https://arxiv.org/pdf/2405.19614)<br>
  应对传感器噪声，运动模糊，长时slam。缝了ORB VO和online 3dgs。
- [MGS-SLAM: Monocular Sparse Tracking and Gaussian Mapping with Depth Smooth Regularization](https://arxiv.org/pdf/2405.06241)<br>
  稀疏VO，用关键帧做fast MVS用以稠密3DGS。
- [**Multi-Session SLAM with Differentiable Wide-Baseline Pose Optimization**](https://openaccess.thecvf.com//content/CVPR2024/papers/Lipson_Multi-Session_SLAM_with_Differentiable_Wide-Baseline_Pose_Optimization_CVPR_2024_paper.pdf)<br>
  普林斯顿Jia Deng组的，multi-session slam。可以考虑把已有的框架给扩成multi-session的。可以了解一下multi-session的设定。相关文章[Asynchronous Multi-View SLAM](https://arxiv.org/pdf/2101.06562) ICRA2021
- [**Matching 2D Images in 3D: Metric Relative Pose from Metric Correspondences**](https://openaccess.thecvf.com//content/CVPR2024/papers/Barroso-Laguna_Matching_2D_Images_in_3D_Metric_Relative_Pose_from_Metric_CVPR_2024_paper.pdf)<br>
  把2d-2d的匹配给拓展到了加入3d metric，可以出带metric的相对位姿。
- [**Salient Sparse Visual Odometry with Pose-only Supervision**](https://arxiv.org/pdf/2404.04677)<br>
  RAL的文章，在DPVO基础上改的，用自监督的光流引导选择稳定的特征点。
- [Incremental Joint Learning of Depth, Pose and Implicit Scene Representation on Monocular Camera in Large-scale Scenes](https://arxiv.org/pdf/2404.06050)<br>
  NeRF slam，video的增量式构建nerf。

以下的需整理：

- [InCrowd-VI: A Realistic Visual-Inertial Dataset for Evaluating SLAM in Indoor Pedestrian-Rich Spaces for Human Navigation](https://arxiv.org/pdf/2411.14358)<br>
- [**MPVO: Motion-Prior based Visual Odometry for PointGoal Navigation**](https://arxiv.org/pdf/2411.04796)<br>
- [Enhanced Monocular Visual Odometry with AR Poses and Integrated INS-GPS for Robust Localization in Urban Environments](https://arxiv.org/pdf/2411.08231)<br>
- [BEV-ODOM: Reducing Scale Drift in Monocular Visual Odometry with BEV Representation](https://arxiv.org/pdf/2411.10195)<br>
- [MAC-VO: Metrics-aware Covariance for Learning-based Stereo Visual Odometry](https://arxiv.org/pdf/2409.09479)<br>
- [ORB-SfMLearner: ORB-Guided Self-supervised Visual Odometry with Selective Online Adaptation](https://arxiv.org/pdf/2409.11692)<br>
- [GEVO: Memory-Efficient Monocular Visual Odometry Using Gaussians](https://arxiv.org/pdf/2409.09295)<br>
- [Panoramic Direct LiDAR-assisted Visual Odometry](https://arxiv.org/pdf/2409.09287)<br>
- [Deep Patch Visual SLAM](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/00272.pdf)<br>
- [Str-L Pose: Integrating Point and Structured Line for Relative Pose Estimation in Dual-Graph](https://arxiv.org/pdf/2408.15750)<br>
- [Towards Real-Time Gaussian Splatting: Accelerating 3DGS through Photometric SLAM](https://arxiv.org/pdf/2408.03825)<br>
- [Correspondence-Free SE(3) Point Cloud Registration in RKHS via Unsupervised Equivariant Learning](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/12030.pdf)<br>
- [GLIM: 3D Range-Inertial Localization and Mapping with GPU-Accelerated Scan Matching Factors](https://arxiv.org/pdf/2407.10344)<br>
- [Semi-Supervised Pipe Video Temporal Defect Interval Localization](https://arxiv.org/pdf/2407.15170)<br>
- [Attenuation-Aware Weighted Optical Flow with Medium Transmission Map for Learning-based Visual Odometry in Underwater terrain](https://arxiv.org/pdf/2407.13159)<br>
- [Robust Monocular Visual Odometry using Curriculum Learning](https://arxiv.org/pdf/2411.13438)<br>


### 0203

- [Dense-SfM: Structure from Motion with Dense Consistent Matching](https://arxiv.org/pdf/2501.14277)<br>
  2025/1挂在arxiv，看上去像是投cvpr的。稠密、多帧SfM，用了3DGS帮助做多帧的匹配。先初始化一个SfM和一个高斯，然后优化高斯+进行稠密化，从高斯中将SfM的3D点给投影到新的帧，建立新的match关系，最后再用网络对点的tracks进行refinement，用BA得到refined SfM。<br>
  可以学学：怎么结合GS做的track extension；可以参考track refinement的网络设计。<br>
  没开源。<br>
  可以从这篇了解一下sfm的几类方法：detector-based(colmap, pixsfm etc.), semi-dense matching(detector-free)(LoFTR/AspanTrans/MatchFormer + PixSfM/DFSfM), dense matching(RoMa/DKM + DFSfM/ours)，同时顺便可以了解匹配的方法。

### 0301

- [MambaGlue: Fast and Robust Local Feature Matching With Mamba](https://arxiv.org/pdf/2502.00462)<br>
  核心设计了MambaAttention，一种基于mamba的self-attention层。提高了运行效率。

### 0313 CVPR'25

#### SLAM相关

- [MAGiC-SLAM: Multi-Agent Gaussian Globally Consistent SLAM](https://arxiv.org/pdf/2411.16785)<br>
  多智能体3dgs SLAM。
- [MNE-SLAM: Multi-Agent Neural SLAM for Mobile Robots]()<br>
- [SLAM3R: Real-Time Dense Scene Reconstruction from Monocular RGB Videos](https://www.arxiv.org/pdf/2412.09401)<br>
  陈宝权老师组的工作。把DUSt3R扩展成了SLAM。主要用sliding window构建submap，然后做对齐。
- [MASt3R-SLAM: Real-Time Dense SLAM with 3D Reconstruction Priors]()

#### 其他

- [**VGGT: Visual Geometry Grounded Transformer**](https://www.arxiv.org/pdf/2503.11651)<br>
  feed-forward network，同时对任意数量的图像输入，输出相机参数、点云、深度图、3D点跟踪。在64张A100上训练9天。<br>
  用tapvid_davis的一些序列测了下，failure case有soapbox, scooter-black, pigs, parkour, motocross-jump, mbike-trick等<br>
  还行的序列loading, libby等<br>

  不能有效的去除动态物体的影响，对于一些非结构化场景（野外等）重建不好，对于像parkour这样还算有结构的，但无纹理较大，视角转动较大的重建得也不好。<br>
  感觉对于视角转动过大的，重建效果都不太好。<br>
  对于室外场景，当包含一些深度较远的部分，效果不好。

- [**MATCHA: Towards Matching Anything**](https://arxiv.org/pdf/2501.14945)<br>
  提出了一种统一的“融合了几何特征、语义特征、对象特征”的视觉特征，在几何匹配、语义匹配、点的时序tracking任务上表较好。主要基于了DIFT和DINOv2这两个工作。<br>
  回头读一下：当前视觉特征的相关工作，matching相关的（几何、语义）、point tracking、以及视觉基础模型。


### 0422

- [**TAPIP3D: Tracking Any Point in Persistent 3D Geometry**](https://www.arxiv.org/abs/2504.14717v1)<br>
  把图像的2d特征unproject成3d特征云，在特征云上用knn做attention。用了Moge做depth estimator，MegaSaM估计相机内外参。point tracks的iterative更新参考了CoTracker3。<br>
  在3d点云上取knn比较慢，可以优化(比如参考MASt3R-SLAM的优化方法？)<br>

### 0423

- [**Back on Track: Bundle Adjustment for Dynamic Scene Reconstruction**](https://arxiv.org/pdf/2504.14516)<br>
  LEAP-VO作者的新作，继续用TAP做动态VO。用了depth估计网络(ZoeDepth)，对于动态物体上的point在估计track时，多估计了一个dynamic motion，把动态物体的track给解耦/恢复成静态场景的track。，再结合深度做BA。<br>
- [**Relative Pose Estimation through Affine Corrections of Monocular Depth Priors**](https://www.arxiv.org/pdf/2501.05446)<br>
  CVPR2025 highlight<br>
  当前深度估计模型，在使用的时候仅仅考虑了scale factor，没考虑shift factor。所以这篇文章提出在求解/匹配的时候，同时要考虑scale和shift factor。这个想法或许不是它第一个提出的，但是它用这个想法设计了几种情况下的求解器（calibrated和uncalibrated等）<br>
  （这篇文章说）这个问题应该是由训练时的损失函数设计问题引入的。<br>
  之前的工作，比如MonoSDF中，设计的depth估计网络其实就是affine invariant的。<br>

### 0503

单目动态场景4d重建相关:

- [**MegaSaM: Accurate, Fast and Robust Structure and Motion from Casual Dynamic Videos**](https://mega-sam.github.io/)<br>
  在大量数据上训练，对任意动态视频进行重建+相机位姿估计。<br>
  cvpr2025 best paper。<br>
- [**TAPIP3D: Tracking Any Point in Persistent 3D Geometry**](https://www.arxiv.org/abs/2504.14717v1)<br>
  把图像的2d特征unproject成3d特征云，在特征云上用knn做attention。用了Moge做depth estimator，MegaSaM估计相机内外参。point tracks的iterative更新参考了CoTracker3。<br>
  在3d点云上取knn比较慢，可以优化(比如参考MASt3R-SLAM的优化方法？)<br>
  效果看上去还行，

### 0614

Point tracking in CVPR2025

- [GS-DiT: Advancing Video Generation with Dynamic 3D Gaussian Fields through Efficient Dense 3D Point Tracking](https://arxiv.org/pdf/2501.02690)
- [Exploring Temporally-Aware Features for Point Tracking](https://arxiv.org/pdf/2501.12218)<br>
  一个针对point tracking问题改进的DIVOv2网络，可以聚合时序的feature，得到的feature可以直接拿来算correlation map。<br>
- [Tracktention: Leveraging Point Tracking to Attend Videos Faster and Better](https://arxiv.org/pdf/2503.19904)
- [TimeTracker: Event-based Continuous Point Tracking for Video Frame Interpolation with Non-linear Motion](https://arxiv.org/pdf/2505.03116)


### 0628

- [LiVOS: Light Video Object Segmentation with Gated Linear Matching](https://www.alphaxiv.org/abs/2411.02818v1)<br>
  视频物体分割。改进了空间-时间记忆网络（STM），其中用linear matching替代了传统stm中的softmax；同时引入了gated linear matching机制。<br>
  网络结构和改动思路可以参考一下。
- [MINIMA: Modality Invariant Image Matching](https://arxiv.org/abs/2412.19412)<br>
  多模态图像匹配。用了一个生成模型去生成多模态图像，提出了一套框架可以微调loftr/lightglue等稀疏/半稀疏/稠密方法。开源的。<br>
  和薛飞的matcha考虑的任务类似，但是思路不同。<br>


### 0703

要不要试试track-on做vo，解决纯旋转问题？场景是头戴式设备，数据集是egopoints或者epic-fields。

https://data.bris.ac.uk/data/dataset/3l8eci2oqgst92n14w2yqi5ytu<br>
https://data.bris.ac.uk/data/dataset/3h91syskeag572hl6tvuovwv4d<br>
https://epic-kitchens.github.io/2025<br>

纯旋转相关的文章：

- [Equivalent Constraints for Two-View Geometry: Pose Solution/Pure Rotation Identification and 3D Reconstruction](https://arxiv.org/pdf/1810.05863v1)<br>
  2019年的文章<br>
- [RD-VIO: Robust Visual-Inertial Odometry for Mobile Augmented Reality in Dynamic Environments](https://www.alphaxiv.org/html/2310.15072v3)<br>
  24年的文章，章国峰老师组的。对于视觉有纯旋转判定+延迟三角化的操作，可以参考一下。


### 0705

找一下头戴相机/vr/ar之类的数据集

- epic-fields
- [WHU-Helmet Dataset](https://github.com/kafeiyin00/WHU-HelmetDataset?tab=readme-ov-file)
- [Aria系列](https://www.projectaria.com/datasets/aea/)
- [Roller Coaster SLAM Dataset](https://github.com/Factor-Robotics/Roller-Coaster-SLAM-Dataset)
- [SimXR](https://arxiv.org/pdf/2403.06862v1)
- [ADVIO](https://github.com/AaltoVision/ADVIO)<br>
  DPVO在advio_01序列上很差，这个序列中间有一段坐电梯，画面中只有扶梯台阶，dpvo以为相机没有移动，实际上在上升。<br>
  python demo.py --imagedir="/media/knocking/Expansion/datasets/advio/advio-01/iphone/frames.mov" --calib="/media/knocking/Expansion/datasets/advio/ADVIO/calibration/iphone-02.txt" --name advio_01 --viz --save_trajectory <br>
- [TUM-VIE](https://cvg.cit.tum.de/data/datasets/visual-inertial-event-dataset)<br>
  DPVO在running-hard序列上很差，这个序列运动模糊很多，人拿着相机跑得很快。<br>
  python demo.py --imagedir /media/knocking/Expansion/datasets/TUM_VIE/running-hard-vi_gt_data/left_images --calib /media/knocking/Expansion/datasets/TUM_VIE/calibB_left_1024x1024.txt --name "running-hard" --viz --save_trajectory <br>
  track-on在运动极度模糊的情况下也很差，以及在这种场景下如何选择query需要好好选一下。


### 0716

[ICCV'25 paperlist](https://iccv.thecvf.com/Conferences/2025/AcceptedPapers)

**Track相关：**

- [BlinkTrack: Feature Tracking over 80 FPS via Events and Images](https://arxiv.org/pdf/2409.17981)
- A Linear N-Point Solver for Structure and Motion from Asynchronous Tracks
- [SpatialTrackerV2: Advancing 3D Point Tracking with Explicit Camera Motion](https://arxiv.org/pdf/2507.12462)
- [Tracking Tiny Drones against Clutter: Large-Scale Infrared Benchmark with Motion-Centric Adaptive Algorithm]
- [Language Decoupling with Fine-grained Knowledge Guidance for Referring Multi-object Tracking]
- [GSOT3D: Towards Generic 3D Single Object Tracking in the Wild](https://arxiv.org/pdf/2412.02129)
- [Is Tracking really more challenging in First Person Egocentric Vision?]
- [XTrack: Multimodal Training Boosts RGB-X Video Object Trackers](https://arxiv.org/pdf/2405.17773)
- LA-MOTR: End-to-End Multi-Object Tracking by Learnable Association
- MVTrajecter: Multi-View Pedestrian Tracking with Trajectory Motion Cost and Trajectory Appearance Cost
- [**Online Dense Point Tracking with Streaming Memory**](https://arxiv.org/pdf/2503.06471)<br>
  [github](https://github.com/DQiaole/SPOT)
- [**TrackAny3D: Transferring Pretrained 3D Models for Category-unified 3D Point Cloud Tracking**](http://www.cssclab.cn/downloadfile/2025/TrackAny3D_Transferring%20Pretrained%203D%20Models%20for%20Category-unified%203D%20Point%20Cloud%20Tracking.pdf)
- Inter Inertial Poser: Multi-Human Motion Tracking from Sparse Inertial Sensors and Pairwise Inter-Sensor Distances 
- SMSTracker: Tri-path Score Mask Sigma Fusion for Multi-Modal Tracking
- [St4RTrack: Simultaneous 4D Reconstruction and Tracking in the World](https://arxiv.org/pdf/2504.13152)
- [General Compression Framework for Efficient Transformer Object Tracking](https://arxiv.org/pdf/2409.17564)
- [Street Gaussians without 3D Object Tracker](https://arxiv.org/pdf/2412.05548)
- [Event-aided Dense and Continuous Point Tracking: Everywhere and Anytime](https://openreview.net/pdf?id=1GIVx7COef)
- [CoTracker3: Simpler and Better Point Tracking by Pseudo-Labelling Real Videos](https://arxiv.org/pdf/2410.11831)
- COVTrack: Continuous Open-Vocabulary Multi-Object Tracking via Adaptive Multi-Cue Fusion
- [UMDATrack: Unified Multi-Domain Adaptive Tracking Under Adverse Weather Conditions](https://arxiv.org/pdf/2507.00648)
- CAT: A Unified Click-and-Track Framework for Realistic Tracking
- [Attention to Trajectory: Trajectory-Aware Open-Vocabulary Tracking](https://arxiv.org/pdf/2503.08145)
- [What You Have is What You Track: Adaptive and Robust Multimodal Tracking]
- [Multi-View 3D Point Tracking](https://arxiv.org/pdf/2508.21060)
- MATE: Motion-Augmented Temporal Consistency for Event-based Point Tracking
- M$^2$EIT:Multi-Domain Mixture of Experts for Robust Neural Inertial Tracking
- [Efficient Track Anything](https://arxiv.org/pdf/2411.18933)<br>
  [github](https://github.com/yformer/EfficientTAM)<br>
- [AllTracker: Efficient Dense Point Tracking at High Resolution](https://arxiv.org/pdf/2506.07310)<br>
  [github.io](https://alltracker.github.io/)<br>
- ASCENT: Annotation-free Self-supervised Contrastive Embeddings for 3D Neuron Tracking in Fluorescence Microscopy
- [Temporal Unlearnable Examples: Preventing Personal Video Data from Unauthorized Exploitation by Object Tracking](https://arxiv.org/pdf/2507.07483)
- [VOVTrack: Exploring the Potentiality in Raw Videos for Open-Vocabulary Multi-Object Tracking](https://arxiv.org/pdf/2410.08529)
- [**Back on Track: Bundle Adjustment for Dynamic Scene Reconstruction**](https://arxiv.org/pdf/2504.14516)
- ReTracker: Exploring Image Matching for Robust Online Any Point Tracking
- [Decouple and Track: Benchmarking and Improving Video Diffusion Transformers For Motion Transfer](https://arxiv.org/pdf/2503.17350)
- [TrackVerse: A Large-scale Dataset of Object Tracks for Visual Representation Learning](https://github.com/MMPLab/TrackVerse)
- [TAPNext: Tracking Any Point (TAP) as Next Token Prediction](https://arxiv.org/pdf/2504.05579)
- [CoopTrack: Exploring End-to-End Learning for Efficient Cooperative Sequential Perception](https://github.com/zhongjiaru/CoopTrack)

**Odometry相关:**

- [Splat-LOAM: Gaussian Splatting LiDAR Odometry and Mapping](https://arxiv.org/pdf/2503.17491)

**SLAM相关：**

- [SuperEvent: Cross-Modal Learning of Event-based Keypoint Detection for SLAM](https://arxiv.org/pdf/2504.00139)
- [Outdoor Monocular SLAM with Global Scale-Consistent 3D Gaussian Pointmaps](https://arxiv.org/pdf/2507.03737)
- [SEGS-SLAM: Structure-enhanced 3D Gaussian Splatting SLAM with Appearance Embedding](https://segs-slam.github.io/)
- [DyGS-SLAM: Real-Time Accurate Localization and Gaussian Reconstruction for Dynamic Scenes]()
- [ToF-Splatting: Dense SLAM using Sparse Time-of-Flight Depth and Multi-Frame Integration](https://arxiv.org/pdf/2504.16545)
- [Benchmarking Egocentric Visual-Inertial SLAM at City Scale]()
- [4D Gaussian Splatting SLAM](https://arxiv.org/pdf/2503.16710)
- [Underwater Visual SLAM with Depth Uncertainty and Medium Modeling]()

**keypoint相关：**

- [RIPE: Reinforcement Learning on Unlabeled Image Pairs for Robust Keypoint Extraction](https://arxiv.org/pdf/2507.04839)
- SuperEvent: Cross-Modal Learning of Event-based Keypoint Detection for SLAM
- Towards Annotation-Free Evaluation: KPAScore for Human Keypoint Detection
- VoxelKP: A Voxel-based Network Architecture for Human Keypoint Estimation in LiDAR Data
- [ZeroKey: Point-Level Reasoning and Zero-Shot 3D Keypoint Detection from Large Language Models](https://arxiv.org/pdf/2412.06292)
- [ReassembleNet: Learnable Keypoints and Diffusion for 2D Fresco Reconstruction](https://arxiv.org/pdf/2505.21117)
- [Sequential keypoint density estimator: an overlooked baseline of skeleton-based video anomaly detection](https://arxiv.org/pdf/2506.18368)
- [Doodle Your Keypoints: Sketch-Based Few-Shot Keypoint Detection](https://arxiv.org/pdf/2507.07994)

**matching相关：**

- [Towards Open-World Generation of Stereo Images and Unsupervised Matching](https://arxiv.org/pdf/2503.12720)
- Focal Plane Visual Feature Generation and Matching on a Pixel Processor Array
- [Diving into the Fusion of Monocular Priors for Generalized Stereo Matching](https://arxiv.org/pdf/2505.14414)
- Partially Matching Submap Helps: Uncetainty Modeling and Propagation for Text to Point Cloud Localization
- [Learning Few-Step Diffusion Models by Trajectory Distribution Matching](https://arxiv.org/pdf/2503.06674)
- [MAVFlow: Preserving Paralinguistic Elements with Conditional Flow Matching for Zero-Shot AV2AV Multilingual Translation](https://arxiv.org/pdf/2503.11026)
- [RobuSTereo: Robust Zero-Shot Stereo Matching under Adverse Weather](https://arxiv.org/pdf/2507.01653v1)
- [EMatch: A Unified Framework for Event-based Optical Flow and Stereo Matching](https://arxiv.org/pdf/2407.21735)
- MDP-Omni: Parameter-free Multimodal Depth Prior-based Sampling for Omnidirectional Stereo Matching
- SGAD: Semantic and Geometric-aware Descriptor for Local Feature Matching
- [Learning Dense Feature Matching via Lifting Single 2D Image to 3D Space]()
- [BANet: Bilateral Aggregation Network for Mobile Stereo Matching](https://arxiv.org/pdf/2503.03259)
- [Learning Robust Stereo Matching in the Wild with Selective Mixture-of-Experts](https://arxiv.org/pdf/2507.04631)
- [**Stereo Any Video: Temporally Consistent Stereo Matching**](https://arxiv.org/pdf/2503.05549)
- [Global Regulation and Excitation via Attention Tuning for Stereo Matching]()
- [ZeroStereo: Zero-shot Stereo Matching from Single Images](https://github.com/Windsrain/ZeroStereo?tab=readme-ov-file)
- CasP: Improving Semi-Dense Feature Matching Pipeline Leveraging Cascaded Correspondence Priors for Guidance
- [POMATO: Marrying Pointmap Matching with Temporal Motions for Dynamic 3D Reconstruction](https://arxiv.org/pdf/2504.05692)
- [ArgMatch: Adaptive Refinement Gathering for Efficient Dense Matching]()
- [**CoMatch: Dynamic Covisibility-Aware Transformer for Bilateral Subpixel-Level Semi-Dense Image Matching**](https://arxiv.org/pdf/2503.23925)
- [**EDM: Efficient Deep Feature Matching**](https://arxiv.org/pdf/2503.05122)
- [**Mind the Gap: Aligning Vision Foundation Models to Image Feature Matching**](https://www.arxiv.org/pdf/2507.10318v1)
- [Fast Globally Optimal and Geometrically Consistent 3D Shape Matching](https://arxiv.org/pdf/2504.06385)
- ReTracker: Exploring Image Matching for Robust Online Any Point Tracking

### 0719

得看看IROS和ICRA的list

- [Self-supervised Pretraining and Finetuning for Monocular Depth and Visual Odometry](https://arxiv.org/pdf/2406.11019)
- [Self-Supervised Learning of Monocular Visual Odometry and Depth with Uncertainty-Aware Scale Consisten](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=10610075)


### 0721

这个得看一下<br>

- [$\pi^3$: Scalable Permutation-Equivariant Visual Geometry Learnin](https://arxiv.org/pdf/2507.13347)<br>


### 0722

清华最近出了个StreamVGGT，好像是video输入范式/增量式的，可以看一下<br>

- [Streaming 4D Visual Geometry Transformer](https://arxiv.org/pdf/2507.11539), [主页](https://wzzheng.net/StreamVGGT/)<br>

这个组好像比较多online memory的文章，一作[Wenzhao Zheng的主页](https://wzzheng.net/)


### 0807

VLA的一个综述<br>

- [A Survey on Vision-Language-Action Models: An Action Tokenization Perspective](https://www.arxiv.org/pdf/2507.01925)


### 0901

- [Efficient Motion Prompt Learning for Robust Visual Tracking](https://www.arxiv.org/pdf/2505.16321v1)<br>
  里面关于空间位置编码和时间位置编码的小trick回头可以试试（Eq.(3)）。<br>


### 0904

#### [SpatialTrackerV2: 3D Point Tracking Made Easy](https://github.com/henry123-boy/SpaTrackerV2)

tag: `ICCV'25`, `3D`, `multi-view`

详细读一下SpatialTrackerv2的论文。

3. 估计查询点的3D轨迹$\mathcal{T}$时，将其分解成了相机运动$\mathcal{T}_{ego}$和物体运动$\mathcal{T}_{object}$两部分。<br>
   
   1. $\mathcal{T}_{ego}$
      
      初始的深度估计和相机运动：基于VGGT。
  
   2. 联合位姿优化
      
      提出**SyncFormer**，迭代地同时优化：UV空间的轨迹$\mathcal{T}^{2d}$；相机坐标系的轨迹$\mathcal{T}^{3d}$；可见度权重$p^{vis}$；动态权重$p^{dyn}$。相机的位姿$\mathcal{P}$用BA得到。

      2D embeddings和Cotracker3一样，3D embeddings包含3d相关性特征等。其中，3d相关性特征是在归一化point map中当前的点与邻居点的相对位移进行harmonic positional encoding得到的，并且在多分辨率上都进行了特征编码。

      SyncFormer调整完一轮$\mathcal{T}_{k+1}^{2d}, \mathcal{T}_{k+1}^{3d}, p_{k+1}^{dyn}, p_{k+1}^{vis}$后，通过Procrustes analysis对齐3d轨迹到世界坐标系，构建BA优化得到相机位姿$\mathcal{P}_{k+1}$。
    
   3. 训练

      在17个数据集上训练。（啊……好多😍好喜欢）分为三大类：带track gt, pose gt的RGB-D数据；带pose gt的RGB-D数据；仅有pose gt或无标注的。

      训练分三个阶段。一阶段，训练前端的网络（VGGT改的估计视频深度和初始相机位姿），64张H20。二阶段，训练SyncFormer，8张H20训3天。三阶段，固定前端网络中的交替注意力层，训整个框架。

4. 实验结果
   
   主要结果是在TAPIP-3D上对比3d tracking的精度。在3d point tracking上是sota。

   深度估计，在室内(tum dyn, bonn, sintel)和室外(kitti, sintel)含动态物体的数据集，比VGGT和MegaSam好（各有优劣）。

   相机位姿估计，在室内外（tum dyn, lightspeed, sintel），和MegaSam差不多。

   2D tracking也是SOTA。




#### Related works about point tracking

Refer to `papers/point_tracking`


### 1005

- [TTT3R: 3D RECONSTRUCTION AS TEST-TIME TRAINING](https://www.arxiv.org/pdf/2509.26645v1)
  
  解决长序列的动态重建问题。在transformer的权重更新里，给memory做更新时，加了个weight，使得每一步更新的量减少。
  
  栋爷说很trick，Cut3r是这篇文章主要对比的工作之一，cut3r是rnn式的，如果update次数过多，会忘记之前的东西（比如训练的时候是30次，但测试更长序列就不行），但是可以用关键帧的更新策略，对于长序列而言不用每步都更新，这种情况下cut3r也能跑下来。这篇文章里，它可以给更新量加很小的weight，也能达到“不忘记历史信息”的效果。

今日完成：

- [x] 用SpaTrackerV2原本的可视化，把tapvid-3d benchmark gt给可视化了。adt和pstudio基本是对的，drivetrack的外参处理不太对，回头再看看。以及tapvid-3d的depth感觉不太好啊，scale在飘，而且和tracked point的tracks有一点点合不上，可能是visualization的问题（里面对depth做了rescale）。


### 1006

**paper reading:**

- [Dense Optical Tracking: Connecting the Dots](https://www.alphaxiv.org/pdf/2312.00786)
  
  CVPR'24

  用tracker做稀疏追踪，然后做最邻近插值插出密集光流，然后再做光流优化。

  在CVO光流的benchmark，和TAP point tracking两个benchmark上对比。在TAP上，first模式的tracking和cotracker相当，strided模式下是sota。（*这个感觉可以理解，因为直观上光流对于构建长时tracking不如point tracking的方法*）

  选点策略：
  - 用一个预训练的光流模型先估计两帧的运动场，用Sobel filter监测运动边界
  - 50\%的点随机采样在运动边界附近5个px内，另一半在整个图像中随机采样。


**今日：**

- SpaTrackerV2的代码只给了demo，没有给training和evaluation，而这两部分有特别多的细节，不太好弄
- 3d tracker还没在EgoPoints这种长时（虽然2d）的benchmark上测过。

- TAPIP3D可以load npz进行inference:
  - video: (72, 480, 640, 3), uint8, 0, 255
  - intrinsics: (72, 3, 3), float32, 0.0, 615.357421875
  - extrinsics: (72, 4, 4), float32, 0.0, 1.0
  - depths: (72, 480, 640), float32, 0.0, 65.53500366210938

**明天TODO：**

- [ ] TAPIP3D感觉比较好follow，看看能不能在这上面搞定训练？
- [ ] 在EgoPoints这个benchmark上测一下？


### 1007

**今日：**

- EgoPoints没有相机位姿、内外参标注。


### 1008

**今日：**

SpaTrackerV2的对比实验，对于query点出画面又进画面的情况：
- 将视频中间的帧给删掉，只保留了开头和末尾query点都在画面里的片段。依然track不上。
- 不管是否删除中间的帧，前端VGGT给出的结果都是好的。位姿是后面track网络里优化过程中出错了。

- 把Pi3加到SpatialTrackerV2里了，正在测✌


### 1009

**今日：**

Track-On2出了，用了DINOv3做特征。
- track-on2代码搞定✌
- track-on2的训练集是cotracker3的kubric_movi_f (120 frames/seq)，和cotracker之前的kubric_movi_f不一样，以前是24帧的序列。在下载了。


### 1013

用到了memory的方法：
Spann3R, CUT3R, TTT3R, PreF3R


### 1014

1. St4RTrack的代码跑通了，但我的故事是否要用这个code base修改，还得再看看。
2. 如果只是为了target online 3d point tracking in ego-motion sequences，感觉可以用RGBD的输入（加一个zoedepth之类的），固定相机坐标系，不用那么纠结位姿的问题，只需要show online 3d tracking并且能处理ego-motion中点消失又出现的问题
   1. 要么也可以用3r来估计两帧的correspondences，利用这个结果来做re-identifying，同时也能得到depth和相对位姿。

Depth现在用了ZoeDepth，也可以用moge？


### 1015

飞哥严选：[WorldMirror: Universal 3D World Reconstruction with Any-Prior Prompting](https://www.arxiv.org/pdf/2510.10726)


### 1016

在往track-on2网络里的feature map里加一个3d的positional encoding。

其他工作的做法：
- [MBPTrack: Improving 3D Point Cloud Tracking with Memory Networks and Box Priors](https://openaccess.thecvf.com/content/ICCV2023/papers/Xu_MBPTrack_Improving_3D_Point_Cloud_Tracking_with_Memory_Networks_and_ICCV_2023_paper.pdf)<br>
  纯3d点云tracking的。只在attention层的query和key上，给coordinates加了positional embeddings.<br>
  它的前作是[CXTrack: Improving 3D Point Cloud Tracking with Contextual Information](https://www.arxiv.org/pdf/2211.08542)，也是这么做的。<br>
  不过这两篇文章本身的输入是3d点云，用的是DGCNN对点云进行的encoding。


### 1028

读读论文：
- [POMATO: Marrying Pointmap Matching with Temporal Motions for Dynamic 3D Reconstruction](https://www.alphaxiv.org/abs/2504.05692v2)
  ICCV'25，Dust3r网络改的。


### 1106

MapAnything在本地测试，512*512图像，6帧0.88秒重建，20帧1.79秒重建。


### 1109

在offset head上动动手脚，多加一些trajectory的/3d的信息作为输入：
- 考虑把2d/3d trajectory(的offset)给encode
- 要不要把camera pose / ray也给encode，或者把MapAnything的相应token给用起来

想起了eccv2022 SimpleRecon加metadata……
- feature dot product: 图像特征的相似度
- ray directions (normalized): 相机坐标系下的3d信息
- reference plane depth: 单目的3d信息
- reference frame reprojected depths
- relative ray angles: ray directions之间的角度
- relative pose distance: 目标帧和源帧之间的相机坐标距离
- depth validity masks


### 1111

Goal: 把tapvid-3d benchmark写进evaluation里
- [x] 加载tapvid-3d数据集
- [ ] 用mapanything给tapvid-3d生成depth等3d信息
- [x] 把2d结果给lift到3d
- [x] 测试

Goal: 在训练中加入3d的记忆和约束
- [x] 加载movi_f时，加载depth和extrinsics等信息
- [x] data augmentation on depth ...
- [ ] 把2d track正确投影到3d world coordinate
- [ ] 添加新的网络，处理3d的记忆


### 1117

Brain Storming

要学到point在3d空间中的运动和时空连续性，在方法/任务建模上尝试两个改动
1. 目前的3d point tracker网络输出是(x_t, y_t, z_t)，要预测运动，应该学到的是(dx, dy, dz)的信息。更进一步，可以从动力学的角度，学point运动的(direction, distance)。在此基础上，可以基于历史的(direction, distance)来修正当前帧的估计。
2. 可不可以把点在3d的运动给建模成分类+回归问题，比如用**存有若干个稀疏运动方向的codebook+refiner**这种框架来做。


### 1121

Brain Storming

预测confidence/uncertainty 改成 预测图像二维空间中的不确定性(2x2协方差矩阵)/世界三维空间中的不确定性(3x3协方差矩阵)。RoMa v2用了这个，在有运动模糊的情况下，误差在模糊的方向上可能更大。


### 1222

**3D fundamental models, tracking**

- [**DePT3R: Joint Dense Point Tracking and 3D Reconstruction of Dynamic Scenes in a Single Forward Pass**](https://arxiv.org/pdf/2512.13122)
  输入rgb视频，输出相机位姿、深度、点云、稠密3d点跟踪。<br>
  有链接，但未开源。<br>
  数值结果，稠密3d点跟踪和重建都很好。<br>

- [**Any4D: Unified Feed-Forward Metric 4D Reconstruction**](https://arxiv.org/pdf/2512.10935)
  CMU的工作。<br>
  输入：和MapAnything一样，RGB + 一堆可选输入（rays, pose, depth, doppler）<br>
  输出：metric + 相机位姿 + 几何（ray directions / predicted depth） + 场景流<br>
  
- [SyncTrack4D: Cross-Video Motion Alignment and Video Synchronization with Multi-Video 4D Gaussian Splatting](https://arxiv.org/pdf/2512.04315)
  输入：多视角的rgb视频(unsynchronized)，dinov3特征，2dtrack，2d光流，估计的/真值的pose+depth<br>
  输出：4DGS。<br>
  方法概述：一个多阶段的处理方法，1. 给每段视频单独搞出4d track，2. cross-video 4d track matching，3. 做synchronization，4. 优化一个统一的4dgs。<br>
  这是有了3d+track结果的后续工作。<br>
  
- [MV-TAP: Tracking Any Point in Multi-View Videos](https://arxiv.org/pdf/2512.02006)
  输入：多视角的rgb视频(synchronized)，query point<br>
  输出：2d的多视角tracks（没有深度没有3d）<br>
  方法：经典的co-tracker一样的iterative方法，不过有不同视角之间的cross-attention。中间有对不同camera视角的encoding（Plucker coordinates）。<br>
  结果还行，在主要的数据集上是sota，在附录里是comparable，比了2d和3d的方法。<br>

- [K-Track: Kalman-Enhanced Tracking for Accelerating Deep Point Trackers on Edge Devices](https://arxiv.org/pdf/2512.10628)
  目的：2d point tracking的加速。<br>
  方法：对关键帧用网络估计，对非关键帧用匀速模型+卡尔曼滤波。对点的位置+速度+不确定性（协方差矩阵）进行了建模，可能可以看看。<br>

- [Generative Video Motion Editing with 3D Point Tracks](https://arxiv.org/pdf/2512.02015)
  用源视频 + pose + 估计好的3d tracks做视频编辑，用的diffusion，3d track做的condition。<br>

- [Tracking-Guided 4D Generation: Foundation-Tracker Motion Priors for 3D Model Animation](https://arxiv.org/pdf/2512.06158)
  在diffusion的特征空间中做track（基于correspondence tracking loss），保持生成的一致性；改进了4dgs。<br>

- [Joint 3D Geometry Reconstruction and Motion Generation for 4D Synthesis from a Single Image](https://www.arxiv.org/pdf/2512.05044)
  生成的工作，从single image直接生成4d点云轨迹，来实现视频生成。<br>

- [Tracking Everything Everywhere across Multiple Cameras](https://ojs.aaai.org/index.php/AAAI/article/view/32839)
  **把Omnimotion给扩展到了多视角**，学习一个双射，把不同视角不同时间戳的像素点映射到一个统一的3d canonical space。这个双射可以自监督学习。<br>

- [DiTracker: Repurposing Video Diffusion Transformers for Robust Point Tracking](https://arxiv.org/pdf/2512.20606)

- [Look Around and Pay Attention: Multi-camera Point Tracking Reimagined with Transformers](https://arxiv.org/pdf/2512.04213)
  多视角point tracking（synchronized）。39fps。<br>


## 2026

### 0101

之前老颜说的[KV-Tracker: Real-Time Pose Tracking with Transformers](https://arxiv.org/pdf/2512.22581)是把pi^3改成stream模式的工作，核心是用了kv-cache。

读了Any4D，一些想法：
- 从测试效果看，动态区域的tracking不够平滑。是否考虑加入平滑项约束作为正则项进行微调？
- 静态区域理论上的scene flow应该是0，然而结果并不是。是否考虑加入静态区域的静止约束作为正则项？
- 作为以上两点的替代方案，如果暂时不能微调网络的话，是否给输出的结果加个后处理？

看了Any4D代码，TODO：
- [x] 改成stream的、基于window的输入，并且把前面已经处理过的帧的结果给再次扔进下一次处理(已经得到的ray_directions, depth_along_ray, cam_trans, cam_quats都可以复用)
- [ ] 把每个window的结果在世界坐标系下对齐（但是如果前面已经复制了cam_trans和cam_quats，那就已经是世界坐标系了？行吧，不太对。）
- [x] 试试把前面已经得到的scale token给继续复用？（其实scale token是训练阶段训好的，测试阶段不变了）

### 0102

跑了下Any4D代码：
- 在本地3090上
  - 显存原因最多只能跑42帧，且已经做了精度量化，花了2秒左右；
  - 25帧化1.1秒。
  - 欸但是改称window_based的处理方式后，windowsize=24，第一个window花了1.1s，后面都只花了0.
- 在服务器的A100-80G上
  - 92帧花52GB显存（应该是没做量化的，因为在40G卡上也能跑但是慢一些），花了3秒多。

发现的一些问题：
- 同一个batch的输出，每一帧的内参不一样，这个是否可以做约束


### 0103

需要被转换坐标的输出：
- pts3d
- cam_trans
- cam_quats
- scene_flow
- *camera_poses*

几个可以用的函数：
- transform_pts3d(pts3d, transformation)
- transform_pose_using_quats_and_trans_2_to_1(quats1, trans1, quats2, trans2)
- relative_pose_transformation(trans_01, trans_02)

Any4D输出的相机位姿T是cam2world，可以把世界坐标系的三维点给转换到相机坐标系中：P_cam = T @ P_world

不对！如果输入的是有intrinsics（ray map）的，输出的raymap依然会变，和输入不一样。


### 0127

V-DPM很慢。在本机（3090）上测，17帧25.78秒。相比之下，Any4D 20帧2秒。


### 0220

Vincent Sitzmann的博客文章：[The flavor of the bitter lesson for computer vision](https://www.vincentsitzmann.com/blog/bitter_lesson_of_cv/)，2026年2月1日。

Rich Sutton的博客文章：[The Bitter Lesson](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)，2019年3月13日。


### 0221

- [VGGT-Motion: Motion-Aware Calibration-Free Monocular SLAM for Long-Range Consistency](https://arxiv.org/pdf/2602.05508)<br>
  把VGGT改成长序列SLAM，针对自动驾驶场景。用上了关键帧、sliding window、对齐、图优化等技术。<br>
  在token阶段，对于车的不同运动模式进行了embedding。<br>
  暂未开源。

- [**TrajVG: 3D Trajectory-Coupled Visual Geometry Learning**](https://xingy038.github.io/TrajVG/)<br>
  在pi^3的网络上多加了个Track head，用来估计3D correspondences。<br>
  暂未开源。

- [**Flow4R: Unifying 4D Reconstruction and Tracking with Scene Flow**](https://shenhanqian.github.io/flow4r)<br>
  暂未开源。<br>
  网络输入图像对，对称处理，估计（相机坐标系下的）场景流和（静态区域）权重。<br>
  用了8张A100/H100，训练大概4天。

- [LongStream: Long-Sequence Streaming Autoregressive Visual Geometry](https://www.arxiv.org/abs/2602.13172)<br>
  暂未开源。<br>
  基于VGGT网络，做Streaming的自回归3D重建。用了关键帧、kvcache等技术。<br>
  18fps，用了32张A100训至少3天（stage1就花了3天）。

- [TTSA3R: Training-Free Temporal-Spatial Adaptive Persistent State for Streaming 3D Reconstruction](https://www.arxiv.org/abs/2601.22615)<br>
  暂未开源。<br>
  解决在长序列3d重建时的灾难性遗忘问题。通过TAUM区分稳定区域和动态区域，从而选择性保留历史信息；通过SCUM识别需要更新的空间区域，避免对稳定几何区域的错误更新。<br>
  效果一般？


### 0222

**VDPM**

- 网络结构主要就是aggregator, decoder, point head, camera head。

- 测一下各个部分的耗时:

aggregator time: 1.765446 seconds
decode time: 4.525165 seconds, avg 0.377097 s/frame
point head time: 1.645535 seconds, avg 0.137128 s/frame
camera head time: 0.083022 seconds
Execution time: 8.021015 seconds for 12 images

aggregator time: 1.841392 seconds
decode time: 9.641138 seconds, avg 0.567126 s/frame
point head time: 0.807591 seconds, avg 0.047505 s/frame
camera head time: 0.119050 seconds
model inference finished
Execution time: 12.411482 seconds for 17 images

aggregator time: 2.119548 seconds
decode time: 22.632245 seconds, avg 0.943010 s/frame
point head time: 0.952443 seconds, avg 0.039685 s/frame
camera head time: 0.191697 seconds
Execution time: 25.898921 seconds for 24 images

aggregator time: 6.110203 seconds
decode time: 94.476820 seconds, avg 1.968267 s/frame
point head time: 19.817495 seconds, avg 0.412864 s/frame
camera head time: 0.114886 seconds
Execution time: 120.525079 seconds for 48 images

aggregator time: 12.515195 seconds
decode time: 527.383065 seconds, avg 5.493574 s/frame
point head time: 142.252627 seconds, avg 1.481798 s/frame
camera head time: 1.118869 seconds
Execution time: 683.297737 seconds for 96 images
GPU: 58274 MB

- aggregator包含了image encoding的backbone，camera token + time token + register token + 图像 patch token的concat，以及帧内self-attention和帧间cross-attention。
  
  - 这个耗时吗？如果不耗时，那直接把整个序列给处理了吧。
  
  - 如果是处理streaming input，比较trick的做法是，aggregator直接对所有帧提取token（但是cross-attention的时候前帧会从后帧中获得信息）。如果要严谨点，那就只能加个mask。

- decoder中用到了time embedding作为attention层的condition（参考文章3.3）

- 网络的输出是：
- result: ['pose_enc', 'pose_enc_list', 'pointmaps']
  - pose_enc: <class 'torch.Tensor'>, torch.Size([1, 17, 9]), torch.float32, -0.03974273428320885, 1.0005029439926147
  - pose_enc_list: <class 'list'>, 4, torch.Size([1, 17, 9]), torch.float32, -0.040348976850509644, 1.0002468824386597
  - pointmaps: <class 'list'>, 17, ['pts3d', 'conf']
    - pointmaps[pts3d]: torch.Size([1, 17, 294, 518, 3]), torch.float32, -0.5402331352233887, 2.065545082092285
    - pointmaps[conf]: torch.Size([1, 17, 294, 518]), torch.float32, 1.0000206232070923, 25.831775665283203
  - 其中，pointmaps是一个长度为S的list，其中第i个元素是一个dict，保存的是所有帧**在第i帧时刻下，在第0帧视角下**的point map和confidence。
  - 其中，pose_enc可以通过pose_encoding_to_extri_intri()提取出extrinsic和intrinsic。其中，extrinsic本来是world to camera，但在visualise.py的实例中inv成 camera to world 4x4 matrix了。

PointOdyssey数据集处理好了。尝试在test / val上面评价3d point map、poses、3d point tracking。

考虑：
- 评测相关问题
  - 如何评测3d
  - 如何评测poses
  - 如何在window之间将correspondence连起来，用来评测3d point tracking
- sliding window相关问题
  - VDPM在sliding window下，如何在window间进行对齐？（乘一个sim3？）
  - 长序列下是否有drifting问题，是否要加BA之类的优化？
  - 是否要加关键帧？


### 0223

PointOdyssey用来测试benchmark的Dataset写好了。

PointOdyssey中，anno.npz中的extrinsics是world to camera transformation matrix。

沿用0222的任务，继续。


### 0224

VDPM网络的输出，通过转化后的extrinsic是world to camera，但是在visualize.py中的compute_predictions()中转换成了camera to world。

或许把point map的evaluation给搞定了。沿用0222的任务，继续。


### 0225

把poses的evaluation给搞定了。

考虑3d point tracking的evaluation：
- 可以先用只在第一帧里visible的点来eval。它们的tracks是 $P_{0}(t_i, \pi_0)$ ，其中t_i是所有的时间戳。
- 再好好想想correspondences如何在window之间连起来？如果要靠overlap的P_{t_i}(t_i, \pi_i)的话，那如何处理


### 0312

St4RTrack的infer.py的保存文件：
- conf1_p0.npy, conf2_p0.npy: (H, W), float32
- img1_p0.png, img2_p0.png
- pts3d1_p0.npy, pts3d2_p0.npy: (H, W, 6), float32. 最后一维(x, y, z, r, g, b).

cab_e_3rd_6
dancingroom1_3rd1_14
dancingroom1_3rd2_5
seminar_g110_0315_ego1_18


### 0326

- [Track4World](arxiv.org/abs/2603.02573)

- [DROID-W](arxiv.org/abs/2603.19076)


### 0402

- [MotionCrafter: Dense Geometry and Motion Reconstruction with a 4D VAE](https://arxiv.org/abs/2602.08961)
  一个生成式4d重建+scene flow。

  主要模块：
  1. 一个4D VAE，将geometry和motion同时encode进4D latent空间。用合成数据集的gt geometry和scene flow做训练。
  2. 一个基于Stable Video Diffusion微调的扩散模型，在4D latent空间里进行扩散。
  
  用的是diffusion，是不是可以自然地用去做3d一致的世界模型？

  **需要调研一下stable video diffusion相关的文章和方法**

- [RayMap3R](https://arxiv.org/abs/2603.20588)
  
  training-free。基于CUT3R的工作。

  两个分支。
  1. 原分支输入图像特征和RayMap特征，预测完整的场景深度和置信度
  2. RayMap分支只输入RayMap特征（因为缺乏图像外观信息，这个分支会利用memory中的长期一致性结构进行预测），会预测出更偏向于静态背景的深度
  3. 将上述两个深度，计算相对深度差异，得到动态区域mask。
  4. 在更新latent时，采用门控更新，抑制动态区域的memory更新
  5. 由于要防止内存漂移，要每50帧要重置一次memory，会导致scale不一致。在重置时算一次Sim(3)。

- [FILT3R](https://arxiv.org/abs/2603.18493)
  
  CUT3R和TTT3R的后续工作，training-free。

  把latent space的更新视为在token空间的随机状态估计问题，用了卡尔曼滤波。并证明CUT3R和TTT3R是卡尔曼滤波的特解。


### 0407

- [Geo4D](https://arxiv.org/abs/2504.07961)


### 0413

- [Self-Improving 4D Preception via Self-Distillation](http://arxiv.org/abs/2604.08532)
  
  对3d fundamental model的自蒸馏方法，可用于VGGT、pi3等。

  1. teacher模型
     1. 输入的帧数更多，上下文更丰富。输入帧数在24-64帧。
     2. 输出伪标签。（梯度截断）
  2. student模型
     1. 输入的帧数更少（teacher的子集）。帧数在2-12帧。随机帧丢弃。
     2. 以teacher的输出为监督目标。
  3. 损失函数：点图预测对齐 + 特征匹配损失（但无一致性增益，故不用）
  4. 更新方式
     1. student通过损失函数直接更新。
     2. teacher通过EMA更新，lambda设为0.995(VGGT)和0.99(pi3)。

- [Mem3R](https://arxiv.org/abs/2604.07279)
  
  长序列流式重建，解决误差积累和时序遗忘问题。基于CUT3R改的。

  1. 隐式记忆：轻量级SwiGLU MLP层，记为f(·)，其权重是test-time training。
     1. 可以通过query q_t，得到位姿先验$\hat{p}_t = f(q_t)$，$\hat{p}_t$替代了CUT3R中的可学习位姿token z_t。
     2. 后面的解码器产生后验位姿p_t后，通过$L(\hat{p}_t, p_t)= <\hat{p}_t, p_t>$更新。
  2. 显式记忆：一组固定数量的token。通过通道级门控更新。

- [Scal3R](https://arxiv.org/abs/2604.08542)
  
  公里级长序列重建，test-time training。基于VGGT加的TTT。

  1. 分段处理（分sliding window），多GPU并行
  2. 在global attn层后加了个轻量的神经全局上下文记忆模块GCM：
     1. GCM学习的是从key映射到value，学好后就可以用query直接查询得到output
     2. GCM需要和VGGT一块的端到端离线训练。32张A800训练3天。
     3. GCM的在线更新阶段，会通过全局上下文同步GCS，通过all-reduce在不同GPU之间同步。

- [HyVGGT-VO](https://arxiv.org/abs/2604.02107)
  
  异步VO。
  
  前端：基于KLT稀疏光流的高效VO + VGGT增加鲁棒性。

  分层后端：第一阶段，基于共视关系的local BA；第二阶段，将VGGT预测的相对位姿作为结构约束，进行局部位姿图优化。

- [PTC-Depth](https://arxiv.org/abs/2604.01791)
  
  针对移动机器人和自动驾驶的单目深度估计。

  1. 利用光流计算相对运动，结合轮式odometry提供的baseline，通过recursive Bayesian update修正深度的绝对尺度。
  2. 从光流中估计相机相对位姿
  3. 将三角测量的稀疏深度，和深度估计fundation model的相对深度进行融合。


### 0414

- [VGGT-SLAM++](https://arxiv.org/abs/2604.06830)
  
  前端：RGB按照视差分成子图（每个子图最多32帧），用VGGT输出深度图、点云、位姿；相邻子图通过Sim(3)对齐。

  DEM子地图构建：

  1. 对VGGT输出的3D点，用RANSAC + SVD拟合主平面（地面/地板）
  2. 将所有点变换到平面对齐的标准正交坐标系(u,v,h)，h为相对平面高度
  3. 高度场光栅化。
  4. 全局DEM切分成2x2米的小tile，每个tile独立索引。
  
  共视图构建：

  1. 每个DEM tile送入DINOv2，加了高斯位置权重（抑制边界噪声）和可见性掩码。
  2. 新查询子地图的chip和全局DEM tile通过余弦相似度算相似性，得分高的认为是共视邻居，在共视图里连边。
  
  后端：对共视图的所有回环边，通过Sim(3)进行优化。
  
- [ViBA](https://arxiv.org/abs/2604.03377)
  
  把可微分BA融合到feature matching框架。

- [StereoVGGT](https://arxiv.org/abs/2603.29368)
  
  基于VGGT的training free，在encoding阶段融合了VGGT(多视角几何)、moge-2(单目深度)、DINOv2(语义)三种特征，保留结构细节和相机几何先验。

  1. 熵最小化权重合并。几种特征通过线性加权得到最终特征，权重通过最小化信息熵得到。
  2. 通过VGGT的frame attention对特征进行调制并加权。

- [Reliev3R](https://www.arxiv.org/abs/2604.00548)
  
  弱监督训练feed-forward recon model，无需3d真值标注。基于pi3做的修改。

  伪标签来源是depth pro估计的深度、cotracker生成的稀疏2d点对应。

- [Robust 4D Visual Geometry Transformer with Uncertainty-Aware Priors](https://arxiv.org/abs/2604.09366)
  
  基于VGGT的training free。动态场景重建框架，解决VGGT因运动物体导致的几何歧义和姿态漂移问题。

  动态区域的本质是多视图几何中表现的**高不确定性**：注意力方差大、局部几何不一致、投影置信度低。

- [Who Handles Orientation? Investigating Invariance in Feature Matching](https://arxiv.org/abs/2604.11809)
  
- [Online3R](https://arxiv.org/abs/2604.09480)

- [Point2Pose](https://arxiv.org/abs/2604.10415)

- [LoMa](https://arxiv.org/abs/2604.04931)
  
- [TAPNext++](https://arxiv.org/abs/2604.10582)

- [IncVGGT](https://www.scholar-inbox.com/paper/p2rlao/detail)
  
- [DINO-VO](https://arxiv.org/abs/2604.04055)
  
- [ReFlow](https://arxiv.org/abs/2604.01561)



### 0422

关于VDPM网络如何改成时序增量的处理方式：

- 原本的VDPM网络
  - Aggregator：VGGT网络，24层alternate attention block，每个block内一层self-attn + 一层global-attn。第4、11、17、23层（从0开始）的特征会输出给Decoder。
  - Decoder：两层alternate conditional attention block，用的时候会以不同帧的time token为condition。

- 方案1：只在Aggregator里的global attn层加causal attn，可以得到一个时序上增量式的temporal corresponding aware的latent feature。然后把Decoder + camera head + point head 看作统一的decode模块，既可以解码出每一帧各自时刻下的point map，也可以解码出any frame at any time。**Why should we do this?** The Aggregator in original VDPM is time efficient enough.


### 0423

VDPM原版用的数据集：

- ScanNet++: 04只有一部分，05没有
- Blended-MVS
- Kubric-F
- Kubric-G
- PointOdyssey: 04 05都有
- Waymo



现在,我在之前的代码上进行了一些debug.我现在发现,VDPM一开始的inference()中,之所以self.aggregator阶段可以对所有帧一起处理,而self.decoder阶段有个for循环,这么做的原因是,self.decoder这个网络本质上是一个conditional


HTTPS_PROXY=http://127.0.0.1:7890 CUDA_VISIBLE_DEVICES=0,1,2,3,4,5,6,7 torchrun --nproc_per_node=8 --master_port=14725 train_distill.py \
    --dataset data/point_odyssey \
    --S 20

TODO: 
- [ ] 更多的数据集
- [ ] 训练方式：loss是用教师-学生网络，还是像StreamVGGT那样用真值
- [ ] inference方式：增量式
- [ ] 论文表1表2测评


### 0425

check一下flashattention是否支持attn_mask

考虑利用decoder里的attention稀疏性、、、


### 0426

可以用pytorch自带的FlexAttention，它可以自定义任何attention mask，或者可以进行score modification。

仔细check一下decoder里四层layer中global attention score的特点：
- agg04_layer3: 对每一帧的相应位置邻域空间都有较高的相应
- agg11_layer2 & agg11_layer3: 动态区域和静态区域的分布不一样，动态区域的attention主要集中于动态区域，静态区域的attention似乎均匀分布在整张图里。

- agg17_layer0: 同上，不过time condition现象更明显
- agg17_layer1: 高相应只集中在time condition前后帧+匹配邻域
- agg17_layer2: 动态区域高相应只集中在time condition前后帧+匹配区域，静态区域高相应集中在每一帧的匹配区域，当然time condition帧的相应总体最高。
- agg17_layer3: 高相应只集中在time condition前后帧+匹配邻域

- agg23_layerX: 似乎aggregator23层特征在decoder中任意层都在向time=0帧（及1 2 3帧等）看齐，似乎是在对齐世界坐标系。

初步结论：
- agg17的layer1 2 3在对特征进行time conditioning matching，会在target timestamp中的对应位置附近相应很高。对layer 1 2 3，可以将attention限制在(t - target_t)=3, 2, 1帧的范围。
- agg23的layer1 2 3在将特征给对齐至世界坐标系(t=0)，会在t=0(和最后一帧)的响应比较显著。可以考虑layer 2 3，可以将attention限制在头4后4+头2后2帧里。


我发现在原版VDPM的预训练权重中,Decoder中间的global attention呈现非常明显的稀疏性.具体而言,Decoder会输入Aggregator的中间层特征,并提取出第4,11,17,23层特征,再进行Decoder里的各种attention.其中,第17层aggregator特征在decoder里进行global
attention时,在第1,2,3层(从第0层开始计数,不包含第0层)中计算global attention时,只对目标time condition帧及前后帧有较高的相应.现在,我在debug_code/debug_flex_attn.py这个文件中,知道了在计算attention的时候可以通过flex_attention来高效地处理带自定义attention
mask的attention.请帮我结合以上要求,用flex_attention的实现方式,在decoder中对第17层aggregator特征,在第1,2,3层global
attention时构建相应的mask,使得计算attention的时候,第1层只局限在cond_view_idxs前后3帧,第2层只局限在cond_view_idxs前后2帧,第3层只局限在cond_view_idxs前后1帧.


### 0427

把scannetpp数据集加上去了。并且在采用先用教师模型生成pseudo label，再用学生训练的模式。

把special attention的attn_mask给加上去了（decoder中agg17和agg23的特殊attention mask），但是用在torch上训练会增加显存开销和和增加训练时长。

改成flex_attention似乎没调成功。

或许也可以直接在Attention层，直接提取并减少kv的维度？这样就不需要再构建attn_mask了：
- agg17每一帧的token都只能看见condition frame和前后帧。如果同一个sample每一帧的condition frame都是同一帧，那可以把其他kv全丢弃。
- agg23所有token都只能看见头+尾几帧。可以把其他kv全丢弃。
- 不过以上这种做法，无法让每一帧同时只看到自己帧。


### 0602

- [OrthoReg](https://www.bilibili.com/video/BV1HmduBqEWh)

  预训练模型融合(https://zhuanlan.zhihu.com/p/677088727)，任务正交正则化。

- [RAE v2](https://www.bilibili.com/video/BV1VSV961Eq5)

  谢赛宁的RAE第二版。

  预训练ViT的特征天然有层级分布（dino-v2），深层全局语义，浅层局部语义。融合方法：1. 直接将编码器最后K层的特征逐元素相加。2. 拼接最后K层特征后再降维投影。


### 0623

- [Anchor3R](https://arxiv.org/abs/2606.05035)

  长序列visual mapping，流式3d重建。基于VGGT网络，在32张A800训练12天，用了16个数据集。

  1. sliding window形式，并且以当前帧为锚点（世界坐标系原点）来估计位姿和几何

  2. kv-cache，队列存储kv token，只保存patch token相关的kv。（因为pose query是每一个窗口都在变化的）

  3. 位姿图：sliding window每算一次，就在window内部连一次边。在线更新：每一帧的位姿取李代数中值。离线更新：在完成流式扫描后/检测到闭环的时候，进行全局优化（IRLS算旋转+ADMM算平移）

- [SCOPE](https://arxiv.org/abs/2606.21300)

  序列重建，scale-consistent，基于MoGe继续改进。


### 0428

Point Odyssey的image size是540, 960，其他数据集不是，如果图像过大，会爆显存。。。


### 0430

8080: VDPM + causal attention in aggregator
8081: 原版VDPM
8082: VDPM + causal attention + special attention



### 0505

测评计算开销和时间效率，在lab04卡0上：


- 5 frames VDPM:
  aggregator (1×): mean=163.724 ms  std=0.585 ms
  decoder total (5×): mean=749.542 ms  std=1.607 ms
  decoder per call (mean over repeats): mean=149.908 ms  std=0.321 ms
  point_head total (5×): mean=98.955 ms  std=0.403 ms
  point_head per call (mean over repeats): mean=19.791 ms  std=0.081 ms
  camera_head (1×): mean=7.614 ms  std=0.048 ms
  wall (agg + all dec + all ph + cam): mean=1020.089 ms  std=1.665 ms
  peak torch.cuda.max_memory_allocated: 9.040 GiB
  peak torch.cuda.max_memory_reserved:  10.773 GiB

- 5 frames StreamDPM:
  aggregator:
    total (sum over 5 frames, one sequence): mean=290.007 ms  std=1.243 ms
    mean per frame: 58.001 ms
    last frame (t=4): mean=62.986 ms  std=0.469 ms
  decoder (full prefix, internal cond_tokens):
    total (sum over 5 frames, one sequence): mean=442.787 ms  std=1.267 ms
    mean per frame: 88.557 ms
    last frame (t=4): mean=148.114 ms  std=0.628 ms
  camera_head:
    total (sum over 5 frames, one sequence): mean=24.782 ms  std=0.932 ms
    mean per frame: 4.956 ms
    last frame (t=4): mean=4.925 ms  std=0.024 ms
  point_head:
    total (sum over 5 frames, one sequence): mean=66.092 ms  std=0.509 ms
    mean per frame: 13.218 ms
    last frame (t=4): mean=19.634 ms  std=0.188 ms
  wall (per-frame segment):
    total (sum over 5 frames, one sequence): mean=830.093 ms  std=1.705 ms
    mean per frame: 166.019 ms
    last frame (t=4): mean=237.391 ms  std=0.763 ms
  peak torch.cuda.max_memory_allocated: 10.598 GiB
  peak torch.cuda.max_memory_reserved:  12.592 GiB

- 8 frames StreamDPM:
  aggregator:
    total (sum over 8 frames, one sequence): mean=478.579 ms  std=2.536 ms
    mean per frame: 59.822 ms
    last frame (t=7): mean=69.282 ms  std=0.661 ms
  decoder (full prefix, internal cond_tokens):
    total (sum over 8 frames, one sequence): mean=1092.747 ms  std=4.517 ms
    mean per frame: 136.593 ms
    last frame (t=7): mean=249.409 ms  std=1.383 ms
  camera_head:
    total (sum over 8 frames, one sequence): mean=41.373 ms  std=0.083 ms
    mean per frame: 5.172 ms
    last frame (t=7): mean=5.176 ms  std=0.020 ms
  point_head:
    total (sum over 8 frames, one sequence): mean=149.146 ms  std=0.699 ms
    mean per frame: 18.643 ms
    last frame (t=7): mean=30.474 ms  std=0.246 ms
  wall (per-frame segment):
    total (sum over 8 frames, one sequence): mean=1774.745 ms  std=6.926 ms
    mean per frame: 221.843 ms
    last frame (t=7): mean=356.768 ms  std=1.791 ms
  peak torch.cuda.max_memory_allocated: 12.015 GiB
  peak torch.cuda.max_memory_reserved:  15.775 GiB

- 10 frames VDPM:
  aggregator (1×): mean=375.249 ms  std=2.071 ms
  decoder total (10×): mean=3277.705 ms  std=12.789 ms
  decoder per call (mean over repeats): mean=327.770 ms  std=1.279 ms
  point_head total (10×): mean=394.096 ms  std=1.624 ms
  point_head per call (mean over repeats): mean=39.410 ms  std=0.162 ms
  camera_head (1×): mean=8.953 ms  std=0.095 ms
  wall (agg + all dec + all ph + cam): mean=4056.485 ms  std=16.218 ms
  peak torch.cuda.max_memory_allocated: 11.214 GiB
  peak torch.cuda.max_memory_reserved:  13.615 GiB

- 10 frames StreamDPM:
  aggregator:
    total (sum over 10 frames, one sequence): mean=651.181 ms  std=1.579 ms
    mean per frame: 65.118 ms
    last frame (t=9): mean=77.460 ms  std=0.257 ms
  decoder (full prefix, internal cond_tokens):
    total (sum over 10 frames, one sequence): mean=1696.849 ms  std=5.107 ms
    mean per frame: 169.685 ms
    last frame (t=9): mean=324.695 ms  std=1.373 ms
  camera_head:
    total (sum over 10 frames, one sequence): mean=49.604 ms  std=0.112 ms
    mean per frame: 4.960 ms
    last frame (t=9): mean=5.021 ms  std=0.051 ms
  point_head:
    total (sum over 10 frames, one sequence): mean=221.057 ms  std=0.751 ms
    mean per frame: 22.106 ms
    last frame (t=9): mean=39.159 ms  std=0.186 ms
  wall (per-frame segment):
    total (sum over 10 frames, one sequence): mean=2637.261 ms  std=6.287 ms
    mean per frame: 263.726 ms
    last frame (t=9): mean=449.250 ms  std=1.467 ms
  peak torch.cuda.max_memory_allocated: 12.960 GiB
  peak torch.cuda.max_memory_reserved:  15.857 GiB

- 15 frames VDPM:
  aggregator (1×): mean=662.805 ms  std=1.845 ms
  decoder total (15×): mean=8120.121 ms  std=15.060 ms
  decoder per call (mean over repeats): mean=541.341 ms  std=1.004 ms
  point_head total (15×): mean=845.202 ms  std=1.594 ms
  point_head per call (mean over repeats): mean=56.347 ms  std=0.106 ms
  camera_head (1×): mean=9.236 ms  std=0.058 ms
  wall (agg + all dec + all ph + cam): mean=9638.028 ms  std=18.098 ms
  peak torch.cuda.max_memory_allocated: 13.481 GiB
  peak torch.cuda.max_memory_reserved:  17.098 GiB

- 15 frames StreamDPM:
  aggregator:
    total (sum over 15 frames, one sequence): mean=1086.558 ms  std=3.071 ms
    mean per frame: 72.437 ms
    last frame (t=14): mean=91.886 ms  std=1.231 ms
  decoder (full prefix, internal cond_tokens):
    total (sum over 15 frames, one sequence): mean=3958.628 ms  std=16.380 ms
    mean per frame: 263.909 ms
    last frame (t=14): mean=538.802 ms  std=3.093 ms
  camera_head:
    total (sum over 15 frames, one sequence): mean=76.756 ms  std=0.853 ms
    mean per frame: 5.117 ms
    last frame (t=14): mean=5.188 ms  std=0.156 ms
  point_head:
    total (sum over 15 frames, one sequence): mean=469.387 ms  std=1.626 ms
    mean per frame: 31.292 ms
    last frame (t=14): mean=56.172 ms  std=0.302 ms
  wall (per-frame segment):
    total (sum over 15 frames, one sequence): mean=5628.286 ms  std=19.905 ms
    mean per frame: 375.219 ms
    last frame (t=14): mean=696.186 ms  std=3.176 ms
  peak torch.cuda.max_memory_allocated: 15.296 GiB
  peak torch.cuda.max_memory_reserved:  24.307 GiB

- 24 frames VDPM:
  aggregator (1×): mean=1309.393 ms  std=1.532 ms
  decoder total (24×): mean=24053.326 ms  std=20.767 ms
  decoder per call (mean over repeats): mean=1002.222 ms  std=0.865 ms
  point_head total (24×): mean=2142.302 ms  std=3.144 ms
  point_head per call (mean over repeats): mean=89.263 ms  std=0.131 ms
  camera_head (1×): mean=7.793 ms  std=0.058 ms
  wall (agg + all dec + all ph + cam): mean=27513.891 ms  std=24.888 ms
  peak torch.cuda.max_memory_allocated: 19.180 GiB
  peak torch.cuda.max_memory_reserved:  25.496 GiB

- 24 frames StreamDPM:
  aggregator:
    total (sum over 24 frames, one sequence): mean=2033.681 ms  std=10.869 ms
    mean per frame: 84.737 ms
    last frame (t=23): mean=115.102 ms  std=0.425 ms
  decoder (full prefix, internal cond_tokens):
    total (sum over 24 frames, one sequence): mean=11094.195 ms  std=24.992 ms
    mean per frame: 462.258 ms
    last frame (t=23): mean=1000.606 ms  std=2.107 ms
  camera_head:
    total (sum over 24 frames, one sequence): mean=123.127 ms  std=0.408 ms
    mean per frame: 5.130 ms
    last frame (t=23): mean=5.239 ms  std=0.169 ms
  point_head:
    total (sum over 24 frames, one sequence): mean=1148.537 ms  std=5.730 ms
    mean per frame: 47.856 ms
    last frame (t=23): mean=88.934 ms  std=0.465 ms
  wall (per-frame segment):
    total (sum over 24 frames, one sequence): mean=14484.779 ms  std=27.839 ms
    mean per frame: 603.532 ms
    last frame (t=23): mean=1216.233 ms  std=2.320 ms
  peak torch.cuda.max_memory_allocated: 20.849 GiB
  peak torch.cuda.max_memory_reserved:  29.705 GiB

- 32 frames VDPM:
  aggregator (1×): mean=2097.570 ms  std=1.355 ms
  decoder total (32×): mean=48665.138 ms  std=20.665 ms
  decoder per call (mean over repeats): mean=1520.786 ms  std=0.646 ms
  point_head total (32×): mean=3817.640 ms  std=1.970 ms
  point_head per call (mean over repeats): mean=119.301 ms  std=0.062 ms
  camera_head (1×): mean=8.551 ms  std=0.050 ms
  wall (agg + all dec + all ph + cam): mean=54590.460 ms  std=21.122 ms
  peak torch.cuda.max_memory_allocated: 26.300 GiB
  peak torch.cuda.max_memory_reserved:  35.203 GiB

- 32 frames StreamDPM:
  aggregator:
    total (sum over 32 frames, one sequence): mean=3036.046 ms  std=4.167 ms
    mean per frame: 94.876 ms
    last frame (t=31): mean=135.402 ms  std=0.184 ms
  decoder (full prefix, internal cond_tokens):
    total (sum over 32 frames, one sequence): mean=21488.809 ms  std=29.344 ms
    mean per frame: 671.525 ms
    last frame (t=31): mean=1518.450 ms  std=2.755 ms
  camera_head:
    total (sum over 32 frames, one sequence): mean=163.719 ms  std=4.972 ms
    mean per frame: 5.116 ms
    last frame (t=31): mean=5.134 ms  std=0.181 ms
  point_head:
    total (sum over 32 frames, one sequence): mean=2002.326 ms  std=4.354 ms
    mean per frame: 62.573 ms
    last frame (t=31): mean=118.834 ms  std=0.633 ms
  wall (per-frame segment):
    total (sum over 32 frames, one sequence): mean=26836.013 ms  std=34.142 ms
    mean per frame: 838.625 ms
    last frame (t=31): mean=1786.123 ms  std=3.308 ms
  peak torch.cuda.max_memory_allocated: 27.521 GiB
  peak torch.cuda.max_memory_reserved:  37.432 GiB


### 0715

TODO 关于PointOdyssey合成数据集的渲染管线:
- [x] outdoors环境的一堆add-on，好像成功运行了
  - [x] HDRI Haven: 下了个blender 4.5的add-on，不过data/hdri里已经有一些例子了，同时去[官网](polyhaven.com/hdris)手动下载了部分hdri场景，总计25个。
  - [x] AMASS: 下了个CMU的子集
  - [x] Mannequin Challenge
  - [x] PartNet: 下载完了，但是如何放在data/里还得看看 (https://github.com/kevin-kaixu/partnet-symh)
  - [x] GSO: data/GSO 里自带一些(https://app.gazebosim.org/GoogleResearch/fuel/collections/Scanned%20Objects%20by%20Google%20Research)，另外下载了总计999个物品。
  - [x] BlenderKit: 下载完了，以add-on形式安装了
  - [x] Mixamo: 根据(https://github.com/y-zheng18/point_odyssey/issues/26)下载并预处理，处理完毕
- [ ] outdoors + animal环境的一堆add-on
  - [ ] DeformingThings4D: 好像 data/deformingthings4d 自带一些了
- [ ] indoors环境的一堆add-on
  - [x] Egobody: 处理好了
  - [ ] GIMO
  - [ ] BlenderKit
  - [ ] 3D-front
  - [ ] Mixamo
  - [ ] Turbosquid


### 0719

全景四维重建TODO：
- [ ] 如何测试？
  - 测试内容：测point cloud、depth estimation、camera pose？
  - 测试数据：用什么benchmark？用现成的？自己造？


### 0721

Rich Sutton 分享 at 智元

Continual learning from experience, the most important part to learn may be perception model / state model. 其他选项：policy, transition model。


### 0726

pano4dr

需要的数据集：
- [x] PanoCity: done, outdoor
- [x] Matterport3d: 原始数据没包含pano数据，已生成，indoor
- [x] Stanford2d3ds: done, indoor
- [x] Structure3D: done, indoor
- [x] pano_point_odyssey: done, indoor/outdoor, dynamic

已将以上数据集加入训练。


### 0809

让agent帮我整理了以下近几年的panorama数据集，请看pano_3drecon。

下载好了：360VO

正在下载：Helvipad。


### 0812

看看新的数据集。可能可以用的有：

- PanoHK360：https://huggingface.co/datasets/adadai3132/PanoHK360，4.72TB，HF上还未通过申请

- OmniStereo：https://rvlab.snu.ac.kr/research/omnistereo，有urban和things(?)两个动态子集，以及house静态子集。它们都有training和test的划分。有深度，没相机位姿。

- Deep360：

正在下载：OmniStereo (urban, things两个子集)


### 0815

准备的数据集：

- PanoCity, 合成，静态室外，深度+位姿gt，有train/val/test split

- Matterport3D, 真实，静态室内，深度+位姿gt，有全split

- Stanford2D3DS, 真实，静态室内，深度+位姿gt，有全split

- AirSim360——Omni360_Scene, 室外，合成，静止，深度+位姿gt。**只用于训练。已检查。**

- TartanAir V2 / TartanGround, 合成，静态，挑战轨迹，深度+位姿gt。https://github.com/colmap/colmap/releases/tag/datasets-tartanair-v2-v1，split待造。**这是一个benchmark，深度无法正确读取？它的原版是https://huggingface.co/datasets/theairlabcmu/tartanair2，完整的有54.3T，可以用于训练。另外一个是tartanground。全部omni的数据需要3.6T。正在下载部分用于训练。是否用一个就行了？**

- PanoPointOdyssey, 合成，动态室内外，深度+位姿gt，indoor最后10个序列测试，outdoor最后20个序列测试。**已检查。**

- 360DVO Dataset, 真实网络视频，动态，位姿△ SfM 伪 GT，无 depth，是个benchmark/split待造。**考虑只用这个数据集做测试？**

- helvipad, 真实，动态，深度gt，绝对轨迹弱，有全split。**深度并没有和rgb对齐，考虑不用这个数据集**

- OmniStereo, urban、omnithings和omnihouse子集，合成，动态，深度gt，urban前700帧训练后600帧测试，things前9216场景训练后1024场景测试，已转成panorama。**things和house并不是在同一场景里序列采集的，它的每一帧都是一个独立场景，不能用。只用urban训练+测试。**

- Deep360, 合成，室外，自动驾驶，深度gt，有全split。**已检查格式。**

- 360+x, 真实，动态，相机不动，没有深度gt，split待造。**只用于自蒸馏训练？**


### 0820

表1：位姿
PanoCity, Matterport3D, Stanford2d3ds，PPO, 360DVO

表2：深度
PanoCity, Matterport3D, Stanford2d3ds, PPO, OmniStereo-urban, deep360


### 0824

今日todo:

- [x] 在开哥的节点上把docker conda环境配好

- [x] 下载并准备表1 表2需要evaluation的方法

- [x] 准备好pano4dr对表1 表2新增数据集的evaluation

  - [x] 现在还差360DVO。

- [x] 把我们的方法进行表1 表2的evaluation

- [x] 老颜之前说，可以让vggt、pi3这种来试一试 erp->multi-view pinhole 的效果？在panovggt中，试过pi3 erp->12-view pinhole。现在正在跑 vggt-omega 的 12-view pinhole。只在我们新造的数据集pano_point_odyssey上很差，那就只比这个吧。

- [x] 把**其他方法**在表1 表2上运行

  - [x] UniFuse，测毕

  - [x] BiFuse++, BiFusev2，测毕

  - [ ] HoHoNet，缺失pretrained model。

  - [x] EGFormer，测毕

  - [ ] Elite360D，未测，pretrained model已经包含在github repo里了？

  - [x] PanoFormer，测毕

  - [x] OmniFusion，测毕

- [x] 可视化实验。

- [x] teaser 图

- [x] pipeline 图

- [x] 准备论文

  - [x] abstract

  - [x] Intro 逻辑重新理一下

  - [x] 实验表中的数据，能从PanoVGGT中抄的就抄

  - [x] 实验章节，无关细节太多，如测试集有多少个clips，

  - [x] 图注、表注废话太多


### 0902

- [ ] 上传 point odyssey 到百度网盘：正在打包。

- [ ] 测试 vggt-omega 在长序列的表现（pano的/pinhole的）

- [ ] 补充panovggt、其他方法在panopointodyssey上的训练+测试

  - [ ] UniFuse

  - [ ] BiFuse++

  - [ ] EGFormer

  - [ ] PanoFormer

  - [ ] OmniFusion

  - [ ] PanoVGGT


### 0914

决定一下是否要改StreamDPM：要不要把 decoder + point head 改成只输入 source frame + target camera pose + target timestamp 三者输入？？？

是先改SreamDPM的网络并重新训练？还是先攒流式的系统？？？

已有的StreamDPM：

- aggregator部分，是causal attention，测试时可以kv-cache

- decoder部分，是分组attention，包含global attention，time-aware attention 和 world-aware attention，实现层面仍需优化。N帧同时估计

- 经过self-distill training 后，student model (StreamDPM) 的参数拿去用在 global attention 的时候精度反而会提高。

评测目标：

- tracking 精度，query点来自第一帧，跟踪几百上千帧

- 动态重建精度，每个pointmap都是第t帧在各自的时间戳下的图像

- 位姿精度，每一帧的估计相机位姿

然而，新帧进来的时候，需要将第0帧给 time condition 到新时刻下，因此decoder部分无法使用kv-cache。

现在有几种方案：

- 用 self-distill training 后的参数用在 global attention 下，像kv-tracker 一样攒个系统。需要一个轻量的 point decoder。

- 用 self-distill training 后的流式方法攒个系统，仍然需要一个轻量的point decoder。


今日结论：

- 将StreamDPM改成了一个处理流式的系统，有自适应选关键帧、维护kv-cache等。在长序列上跟踪表现良好，比v-dpm和point4d好。


### 0918

check 一下streamdpm的长序列测评代码。

一定要找真问题！！！！！！

- evaluation 一定要一开始就check并且freeze！！！

- 去找point4d作者要一下测评代码。没回复。

- 拿真实数据去测可视化结果。找真问题。

长序列：是ego-motion很复杂的长序列，还是动态部分很多的长序列？作为一个user去找问题，拿手机拍些序列试试。

目前：只是在benchmark上提升，看似有提升，但没解决实际问题。

比如目标20hz，手机拍摄的某些场景似乎ok（compare的baseline会fail,但我的还ok），或者能实时跑。不要单纯只在公认的benchmark上提点。。。

当前，streamdpm网络的上限一定是v-dpm，没理由比他更好。拿数据集真值直接训练？？？

有没有其他正则项？比如光流的loss？self-supervised warping loss？mixture expert？缺乏correspondence的gt，当前是个真问题。可以提一个scalable的supervision方式。

如果要从预训练模型搞蒸馏，那就必须做到极致的efficiency。

另外，“数据闭环”：做一个很好的“评价器”，评价当前方法的结果是否好，用好的结果拿回去作为监督，不好的部分继续再调整。

1. 训练数据本身如何？
2. inference time有没有可以提升？
3. 序列长度更长？

训练 -> 可视化分析 -> 定位问题 -> 调整

倒推：两个月后有个很棒的video demo --> 应该去找当前方法fail的，但我能解决的场景 --> 这背后的问题是什么

真问题：correspondence gt缺乏；online streaming 系统的效率低；屌炸的实拍demo，当前方法解决不了的，同时定位其背后的问题。

找难demo，测运行速度，测序列长度。


### 0924

长序列/大场景 + 在线的/流式的 + 4d recon + point tracking。没什么好的实际应用场景？

在真实世界中执行任务的机器人：

- 因为真实世界是动态的，因此需要在线/流式的感知，一是要时时刻刻感知到世界的新变化（增量性），二是要实时处理这些新变化（实时性，在线性）。

- 以什么形式来表示世界？为什么要用 4d recon + point tracking 来表示？前者表示几何，后者表示对应关系/运动情况。这是一种物体无关的、关节无关的、运动方式无关的表示形式，既可以表示刚体运动、也可以表示人体/动物的关节运动、也可以表示柔性物体/非刚体运动。

- 为什么要长序列/大场景？


### 1009

- [MoSE3](https://www.alphaxiv.org/pdf/2610.03716)

  在 pi3 基础上，估计了 3d tracks 和 rigid embeddings，后者用于判断两个点是否属于同一个刚体变换/是否有运动相关性。

  处理非刚体运动时，存在“用局部刚体去拟合”的情况，使得估计的三维表面不连续。对于快速运动、碰撞、弹跳的处理不行，对非刚体运动、表面拉伸的情况处理不行，对重复物体、结构处理不行。

  对于非刚体运动、表面拉伸：是否有更好的建模方式？微分几何？

  对重复物体、快速运动：是否可以引入 sam 等实例分割模型的特征？

- [ARROW](https://ifradlin.github.io/arrow/?cap=mv-track)

  基于 Depth Anything 3 ，可以输入无序的图像集，将基于 timestamp 生成的token改成了基于图像内容生成的身份token（以及DA3的camera token也作为身份token）。


### 1012

- [Point4Cast](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Point4Cast_Streaming_Dynamic_Scene_Reconstruction_and_Forecasting_CVPR_2026_paper.pdf)

  查询源帧在未来某个时刻的点云。用的流式隐状态，而非显示token当作记忆。可以预测下1-10帧的内容。

  没有开源。考虑可以做一个预测-观测-监督的回环？


### 1013

- [Shape of Motion](https://shape-of-motion.github.io/)

  从动态场景视频构建4d高斯，带tracking。但是视角仍局限于源相机周围，从其他视角观看的几何、渲染都不对。

  2025年iccv的highlight，不知道后面有没有新的工作。

关于当前StreamDPM：

最直接能改进的点：增大训练数据；更准的真值/伪真值

像 track-on-r 那样，用多个系统提供真值，用verifier选一个更准的真值？

当前可用的伪真值备选：

- ARROW. 4d重建+tracking

- 4RC. 4d重建+tracking

- OmniX. 4d重建+tracking

- Trace Anything. 4d重建+tracking

- Point4D. 4d重建+tracking，长序列

- V-DPM. 4d重建+tracking

- TAPIP3D. 4d重建+tracking

- MegaSaM. 4d重建

- Lingbot-map. 4d重建

- VGGT-Omega. 4d重建

- MERG3R. 4d重建，支持无需输入。

- LASER. 4d重建

TODO:

- [x] 测以上方法的定性+定量结果，在point odyssey长序列上测。

- [ ] 除了测sliding window形式之外，还测对于 large stride 的结果。

- [ ] 如果把这些离线的网络，用在streamdpm同款的在线系统上，精度表现如何、速度表现如何

- [ ] 测它们对于 disordered 的输入的表现。

难点：

- 各个子专家占用显存很大。

如果不用已有的专家系统，那就选选训练数据集。

同时考虑一下 一个训练样本用多长的序列。


### 1014

灵光一现：用任意的 (x,y,z,t) 对场景进行查询，把 四维时空 和 当下的动态场景 编码进一个连续的隐空间，此时的 (x,y,z) 并不局限于任意帧的相机视角， t 也不局限于任意帧的时间戳。是不是就是4d nerf？


### 1015

我踏马WACV中稿啦！！！

在更多数据集上训练：

- waymo

- [OmniWorld](https://github.com/yangzhou24/OmniWorld)

  里面有很多个子集，有不同的标注情况

  太大了。。。


### 1019

灵光一现：用arrow做全景相机的动态tracking？把erp图像分解成多张pinhole，流式的erp图像就分解成了流式的multi-view pinhole，arrow不要求输入图像是序列输入的视频，因此天然适配。


### 1020

当前StreamDPM可以做的：

- 用数据集真值训练

- 历史token的压缩


### 1027

可不可以把arrow用training-free的方式改成能处理长序列的？


### 1029

arrow本身既可以输入连续视频帧，也可以输入无序图片集合。如果要做长序列/多帧输入，那应该同时在连续帧和无序图片集合上都测一测。

arrow现在推理1000帧+所有帧所有非天空像素的稠密query，瓶颈在 query decoder，encoder部分只需要两分半：
- 不过，有必要对所有帧所有像素query吗？在用arrow的时候一般会怎么用？只需要query稀疏的点吗？ -> 有必要对 query decoder 去做专门的优化加速吗？


### 1113

现在可以的方案：浮点数精度量化；对 context token 进行按图像区域压缩(ct压缩)。

ct压缩时，对decoder不同层处理有不同的效果：
- 对所有层进行压缩。tracking精度下降明显；深度精度几乎不变；位姿精度有所改善，压得越多，改善越多（卧槽？）。decoder速度提升明显，显存无提升。
- 对2 6 7层进行压缩。tracking精度几乎不变/几乎保持原样；深度精度几乎保持原样；位姿精度几乎保持不变。decoder速度有提升，显存有少量增加。


### 1114

TTT挺好。仿照zipmap，用swiglu层替换了 query decoder 中的attention层。

CVPR投稿的两个工作：

- FARROW：
  - 定终版方法
  - 确定长序列的benchmark，测试定量结果

- StreamDPM：
  - 找demo
  - 确定长序列的benchmark，测试定量结果
  - 改论文，增加新的流式系统


### 1127

和栋哥老颜聊了个新课题：

面向带手臂的机器人场景，做一个融合 头部视角/第三人称视角 和 手臂末端视角 的4D重建和点跟踪。

栋哥：
- 这两种摄像头各有各的特点：头部视角/第三人称视角 看的范围更全，但是会被机械臂在任务执行过程中遮挡住一些视角，对于任务范围内的物体的分辨率/细节感知也不够高；手臂末端视角 对于任务范围内的物体看的够细够近，但视角范围很受限。
- 做一个既有全局，又有对于任务相关的场景细节感知的方法。不一定要做主动（比如主动移动摄像头），被动感知就行。
- 直接拿仿真数据集训练和测试就行，重建相关的任务在 sim to real 的gap是比较小的。

老颜提出了一些想法：
- point tracks确实是当前机器人领域的跨本体学习的一种公认比较好用的模态。
- 多相机的时间硬同步问题（真机）
- 可以看看lingbot-v2的报告，它用了dense ba是否也能做好
- 主要的contribution得靠真机实验看，分析问题和暴露问题也得用真机的数据看，仿真只用于训练和定量测试，但方法是否真的有用还得看真机
- 千万不要做基于优化的算法，一定要端到端，这样latents才有应用价值，基于优化算法的tracks结果的价值没那么大
- 看看当前已有的batch based和streaming的效果，看看延迟和速度。做机器人场景大家会很关注 realtime 这个事，如果能一并解决就好了。

开哥提出的想法：
- 能不能融合机器人本体的一些信息，比如当前手臂移动到了什么位置（）
- 抓取的时候，主要靠的是手腕相机，如果把第三人称关掉，仍然可以完成。是否可以只重建重要的那些地方？或者什么时候该看第三人称，什么时候该看第一人称？


### 1203

突发奇想：做一个统一各种相机模型的encoder，因为 Pinhole / 鱼眼 / ERP 等的图像都可以统一到一个单位球面，只是各自的fov不一样而已。不过，在用这个 encoder 之前，需要已知相机内参。


### 1208

得弄合成数据集了。

看loopmap, loop transformer 有感，这些loop的方法类比迭代的优化方法，那类比其他的优化方法是否可以设计其他的网络，比如类比ransac的采样、计算、再对比当前最好结果的优化方式，把当前方法中的global attention改成：进行若干步，每一步随机让所有图像只attention部分采样帧，下一步再attention其他部分采样帧，这样子不断优化下去。

