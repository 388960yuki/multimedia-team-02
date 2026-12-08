Title
AI-Based Image Restoration
Home · Resource Library · Team

AI-Based Image Restoration
Topic 2 — Multimedia Denoising and Restoration · Section 3 Page owner: 李冠緯 (Student ID: 1140318)

1. Core Explanation
AI-Based Image Restoration uses deep learning models—such as convolutional neural networks (CNNs) and pretrained denoisers—to reconstruct clean, sharp images from degraded inputs. Unlike traditional methods that rely on hand-crafted rules or local pixel smoothing, AI approaches benefit from learned priors. By training on large collections of paired or high-quality images, a network learns the statistical patterns of natural edges, textures, and structures, using those learned priors during inference to restore damaged regions without overly blurring fine details.

Within multimedia restoration, three common tasks address distinct types of degradation and reconstruction goals:

Image Denoising: Removes random sensor or transmission noise (such as Gaussian noise) while preserving underlying structures and surface textures.
Image Deblurring: Reverses spatial blur caused by camera shake, object motion, or defocus, either by estimating the blur kernel or by learning a direct mapping from blurred to sharp images.
Super-Resolution (SR): Upscales low-resolution images to higher resolutions. Because high-frequency details are lost during downsampling, the model must infer and synthesize plausible fine textures based on learned visual priors rather than relying solely on pixel interpolation.
In a typical pipeline, degraded inputs pass through feature-extraction layers that capture multi-scale spatial cues, followed by residual learning or prior-guided reconstruction modules.

2. Restoration Pipeline
AI-Based Image Restoration Pipeline

Figure 3.1. End-to-end AI-based image restoration pipeline using learned priors and deep residual learning. The network maps a degraded input y to a clean output x̂ = fθ(y). Diagram concept by 李冠緯; image generated with an AI tool (see AI and Source Use). Concepts based on Zhang et al. (2017) and Dong et al. (2016).

3. Classical vs. AI Restoration
Comparison Dimension	Traditional Image Denoising	AI-Based Image Restoration
Source of Priors	Hand-crafted mathematical or geometric assumptions (e.g., local smoothness, non-local self-similarity)	Feature patterns automatically learned from large image datasets (learned priors)
Task Scope	Usually designed for a single known degradation (such as a specific noise type)	Shared architectures can address denoising, deblurring, and super-resolution
Detail & Texture Preservation	Heavy noise often leads to over-smoothing or loss of fine texture	Better preserves complex edges and natural textures, though SR tasks risk hallucinating artifacts
Computational Requirements	Most spatial filters are lightweight and require no training phase	Requires offline training and typically relies on GPU acceleration for fast inference
Generalization to Complex Scenes	Parameters are interpretable, but performance drops under mixed real-world degradations	Handles complex, real-world degradations well when trained on diverse degradation data
Sources: Zhang et al. (2017) for learned priors, a single model for several tasks, and comparison with classical denoisers; Wang et al. (2021) for mixed real-world degradations and hallucinated detail. Classical methods are described on Traditional Image Denoising.

4. Connections to other pages
AI methods are easiest to understand by contrast with hand-designed filters: a median or bilateral filter uses a fixed rule, while a CNN learns its rule from data. See Traditional Image Denoising.
Because AI models can synthesize plausible but non-existent detail, metrics such as PSNR and SSIM may not tell the whole story. See Restoration Quality and Applications.
The degradations AI models are trained to remove (Gaussian noise, blur, compression artifacts) are defined on Multimedia Noise and Degradation.
5. Real-world applications
Application 1: Low-Light and Nighttime Photography Denoising
In smartphone and digital camera photography, shooting in low-light environments increases sensor gain and introduces noticeable noise that degrades visual clarity. AI-based denoisers—such as CNN architectures and pretrained denoising models—suppress random noise while preserving fine edges and textures better than simple spatial averaging. In practical camera pipelines, denoising helps retain facial details, signage, and scene structure under dim lighting without turning the image into an overly smoothed or blotchy result.

Cited source: Chen Chen, Qifeng Chen, Jia Xu, and Vladlen Koltun, Learning to See in the Dark (CVPR 2018) — Project page · arXiv:1805.01934

Application 2: Archival Media Restoration and Resolution Enhancement
Historical footage, scanned photographs, and legacy video archives often suffer from combined degradations such as film grain, motion or focus blur, and low spatial resolution. AI-based image restoration—spanning denoising, deblurring, and super-resolution guided by learned priors—helps recover legibility and structural detail so archival collections can be preserved and viewed on modern high-resolution displays. When applying super-resolution in particular, practitioners must treat reconstructed fine details carefully and verify authenticity rather than assuming every high-frequency detail matches the original scene.

Cited source: Xintao Wang, Liangbin Xie, Chao Dong, and Ying Shan, Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data (ICCVW 2021) — Official GitHub repository · arXiv:2107.10833

6. Curated resources
Authoritative Paper | Denoising & Learned Priors

(a) Title and Author/Organization: Beyond a Gaussian Denoiser: Residual Learning of Deep CNN for Image Denoising — Kai Zhang, Wangmeng Zuo, Yunjin Chen, Deyu Meng, Lei Zhang
(b) Resource Type and Year: Journal article (IEEE Transactions on Image Processing), 2017 (arXiv preprint: 2016)
(c) Link / DOI: https://arxiv.org/abs/1608.03981 · DOI: 10.1109/TIP.2017.2662206
(d) Concept Supported: CNN-based image denoising, residual learning, and learned noise priors
(e) Why Learners Should Open It: As a foundational work on deep learning image denoising, it helps learners see why predicting the noise residual—rather than directly outputting a clean image—stabilizes training and preserves detail, making it a strong starting point for comparing against traditional filtering methods.
Authoritative Paper | Super-Resolution

(a) Title and Author/Organization: Image Super-Resolution Using Deep Convolutional Networks — Chao Dong, Chen Change Loy, Kaiming He, Xiaoou Tang
(b) Resource Type and Year: Journal article (IEEE Transactions on Pattern Analysis and Machine Intelligence), 2016 (arXiv preprint: 2015)
(c) Link / DOI: https://arxiv.org/abs/1501.00092 · DOI: 10.1109/TPAMI.2015.2439281
(d) Concept Supported: Image super-resolution, end-to-end CNN feature extraction and reconstruction, and differences from classical interpolation upscaling
(e) Why Learners Should Open It: It is an early landmark paper applying CNNs to single-image super-resolution, helping learners understand how neural networks learn low-to-high resolution mapping instead of relying solely on standard pixel interpolation.
Official Open-Source Repository / Implementation

(a) Title and Author/Organization: BasicSR: Open Source Image and Video Restoration Toolbox — XPixelGroup (Official GitHub Repository)
(b) Resource Type and Year: Open-source codebase and technical documentation (actively maintained repository)
(c) Link / DOI: https://github.com/XPixelGroup/BasicSR
(d) Concept Supported: Image restoration pipelines, pretrained models, and practical workflows across restoration tasks (denoising, deblurring, and super-resolution)
(e) Why Learners Should Open It: Reviewing an organized restoration toolbox and its documentation gives students concrete intuition about real pipelines, input/output formats, and common network architectures beyond mathematical formulations alone.
Tutorial / Learning Documentation

(a) Title and Author/Organization: PyTorch Official Tutorials — PyTorch Documentation Team
(b) Resource Type and Year: Official technical tutorial documentation (actively updated)
(c) Link / DOI: https://pytorch.org/tutorials/
(d) Concept Supported: Convolutional layers, training versus inference modes, and how learned priors emerge from data-driven parameter optimization
(e) Why Learners Should Open It: For readers less familiar with deep learning mechanics, official tutorials provide a clear bridge explaining how models acquire visual features from training data.
Application Case Study & Blind Restoration

(a) Title and Author/Organization: Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data — Xintao Wang, Liangbin Xie, Chao Dong, Ying Shan
(b) Resource Type and Year: Workshop paper (IEEE/CVF ICCVW), 2021
(c) Link / DOI: https://arxiv.org/abs/2107.10833
(d) Concept Supported: Blind restoration under mixed real-world degradations (noise, blur, compression, downsampling) and archival/real-world media enhancement
(e) Why Learners Should Open It: It shows how training on synthetic multi-degradation pipelines bridges the gap between clean benchmarks and messy real-world images, while illustrating the trade-off between sharp textures and hallucinated detail.
Application Case Study | Low-Light Imaging

(a) Title and Author/Organization: Learning to See in the Dark — Chen Chen, Qifeng Chen, Jia Xu, Vladlen Koltun
(b) Resource Type and Year: Conference paper (IEEE/CVF CVPR), 2018
(c) Link / DOI: https://arxiv.org/abs/1805.01934 · Project page
(d) Concept Supported: End-to-end CNN processing of raw low-light sensor data, and the See-in-the-Dark (SID) dataset of short-exposure images paired with long-exposure references
(e) Why Learners Should Open It: It shows how paired training data (dark, noisy input vs. long-exposure reference) lets a network learn low-light restoration that a traditional processing pipeline handles poorly.
7. Learning reflection
Through exploring AI-based image restoration, I gained a fundamental understanding of how deep neural networks transition image processing from hand-crafted mathematical heuristics to data-driven, end-to-end learning. The most critical takeaway is the concept of "learned priors"—how networks trained on massive datasets can implicitly learn the natural statistical structure of clean images to restore lost details such as high-frequency textures in super-resolution or sharp edges in deblurring.

Misconception / limitation. A common misconception I unlearned was viewing AI restoration as a magical pixel recovery tool. In truth, especially in tasks like single-image super-resolution (SR), the model often synthesizes plausible fine textures rather than retrieving exact original high-frequency details. This introduces a practical trade-off: deep models can hallucinate realistic-looking artifacts or over-smooth complex non-Gaussian noise if the training distribution differs from the real-world degradation.

Verified claim. "Predicting the noise residual instead of the whole clean image helps deep denoising networks train well." Verified in Zhang et al. (2017), whose abstract states that residual learning and batch normalization are used to speed up training and boost denoising performance.

AI and Source Use
Author: 李冠緯 / 1140318 Section: Topic 2, Section 3 — AI-Based Image Restoration (Denoising, Deblurring, and Super-Resolution) Contribution: Author of the core explanation, structured comparison table, contextual internal links, application case studies, and pipeline diagram concept.

AI Assistance & Reference Disclosure: AI tools (Large Language Model) were used during the drafting phase to help structure the text in educational English terminology, format the Markdown table, and generate the image for Figure 3.1 (AI-Based Image Restoration Pipeline). All technical explanations, academic references (Zhang et al., 2017; Dong et al., 2016; Chen et al., 2018; Wang et al., 2021), and conceptual connections were cross-checked against the cited academic literature to ensure accurate terminology and avoid misinformation.

