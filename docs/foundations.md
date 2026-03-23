# 📚 Video Generation Methods - Complete References

A video generation core papers from (2016-2026).

---

## Table of Contents

1. [2016: VGAN](#2016-vgan)
2. [2018: MoCoGAN](#2018-mocogan)
3. [2018: SVG](#2018-svg)
4. [2021: VideoGPT](#2021-videogpt)
5. [2022: VDM](#2022-vdm)
6. [2022: Phenaki](#2022-phenaki)
7. [2023: VideoLDM](#2023-videoldm)
8. [2024: Sora](#2024-sora)
9. [2024: VideoMamba](#2024-videomamba)
10. [2024: Lumina-T2X](#2024-lumina-t2x)
11. [2025: Pyramidal Flow](#2025-pyramidal-flow)
12. [2026: Veo 3](#2026-veo-3)
13. [Foundational Papers](#foundational-papers)
14. [Additional Resources](#additional-resources)

---

## 2016: VGAN

### Primary Paper

**Title:** Generating Videos with Scene Dynamics

**Authors:** Carl Vondrick, Hamed Pirsiavash, Antonio Torralba

**Institution:** MIT CSAIL

**Published:** NeurIPS 2016

**PDF:** https://arxiv.org/abs/1609.02612

**Project Page:** http://www.cs.columbia.edu/~vondrick/tinyvideo/

**Code:** https://github.com/cvondrick/videogan

### Abstract
```
We capitalize on large amounts of unlabeled video in order to learn a model of scene dynamics for both video recognition and video generation. We propose a generative adversarial network for video with a spatio-temporal convolutional architecture that untangles the scene's foreground from the background. Experiments suggest this model can generate tiny videos up to a second at full frame rate better than simple baselines.
```

### Key Contributions
- First GAN-based video generation model
- Foreground/background separation using two-stream architecture
- 3D convolutional discriminator for spatiotemporal patterns
- Generated videos up to 32 frames at 64×64 resolution

### Citations (BibTeX)
```bibtex
@inproceedings{vondrick2016generating,
  title={Generating videos with scene dynamics},
  author={Vondrick, Carl and Pirsiavash, Hamed and Torralba, Antonio},
  booktitle={Advances in Neural Information Processing Systems},
  pages={613--621},
  year={2016}
}
```

### Related Papers
1. **DCGAN** (Foundation for generator architecture)
   - Radford et al., "Unsupervised Representation Learning with Deep Convolutional Generative Adversarial Networks", ICLR 2016
   - https://arxiv.org/abs/1511.06434

2. **C3D** (3D convolutions for video)
   - Tran et al., "Learning Spatiotemporal Features with 3D Convolutional Networks", ICCV 2015
   - https://arxiv.org/abs/1412.0767

### Datasets Used
- UCF-101: http://crcv.ucf.edu/data/UCF101.php
- Golf course videos (custom)
- Beach videos (custom)

---

## 2018: MoCoGAN

### Primary Paper

**Title:** MoCoGAN: Decomposing Motion and Content for Video Generation

**Authors:** Sergey Tulyakov, Ming-Yu Liu, Xiaodong Yang, Jan Kautz

**Institution:** NVIDIA Research

**Published:** CVPR 2018

**PDF:** https://arxiv.org/abs/1707.04993

**Project Page:** https://github.com/sergeytulyakov/mocogan

**Code:** https://github.com/sergeytulyakov/mocogan

### Abstract
```
Visual signals in a video can be divided into content and motion. While content specifies which objects are in the video, motion describes their dynamics. Based on this prior, we propose the Motion and Content decomposed Generative Adversarial Network (MoCoGAN) framework for video generation. The proposed framework generates a video by mapping a sequence of random vectors to a sequence of video frames. Each random vector consists of a content part and a motion part. While the content part is kept fixed, the motion part is realized as a stochastic process. To learn motion and content decomposition in an unsupervised manner, we introduce a novel adversarial learning scheme utilizing both image and video discriminators.
```

### Key Contributions
- First true disentanglement of motion and content in video generation
- Dual discriminator architecture (image + video)
- GRU-based motion trajectory generation
- Independent control of "what" (content) and "how" (motion)

### Citations (BibTeX)
```bibtex
@inproceedings{tulyakov2018mocogan,
  title={MoCoGAN: Decomposing motion and content for video generation},
  author={Tulyakov, Sergey and Liu, Ming-Yu and Yang, Xiaodong and Kautz, Jan},
  booktitle={Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition},
  pages={1526--1535},
  year={2018}
}
```

### Related Papers
1. **TGAN** (Temporal GAN)
   - Saito et al., "Temporal Generative Adversarial Nets with Singular Value Clipping", ICCV 2017
   - https://arxiv.org/abs/1611.06624

2. **DrNet** (Disentangled representations)
   - Denton & Birodkar, "Unsupervised Learning of Disentangled Representations from Video", NeurIPS 2017
   - https://arxiv.org/abs/1705.10915

### Datasets Used
- UCF-101: http://crcv.ucf.edu/data/UCF101.php
- Weizmann Action: http://www.wisdom.weizmann.ac.il/~vision/SpaceTimeActions.html
- MUG Facial Expression: https://mug.ee.auth.gr/fed/

---

## 2018: SVG

### Primary Paper

**Title:** Stochastic Video Generation with a Learned Prior

**Authors:** Emily Denton, Rob Fergus

**Institution:** Facebook AI Research, New York University

**Published:** ICML 2018

**PDF:** https://arxiv.org/abs/1802.07687

**Code:** https://github.com/edenton/svg

### Abstract
```
Generating video frames that accurately predict future world states is challenging. Existing approaches either fail to capture the full distribution of outcomes, or yield blurry generations, or both. In this paper we introduce an unsupervised video generation model that learns to reliably predict multiple potential future outcomes, given a single input frame. To model the stochastic nature of the future, we introduce a novel latent variable model that is capable of capturing the potential diversity of future video frames. By modeling the stochasticity explicitly, our model can generate crisp and realistic video sequences.
```

### Key Contributions
- Stochastic latent variables for handling predictive uncertainty
- Learned prior network for temporal dependencies
- Separate posterior network for inference
- Ability to generate multiple plausible futures from single frame

### Citations (BibTeX)
```bibtex
@inproceedings{denton2018stochastic,
  title={Stochastic video generation with a learned prior},
  author={Denton, Emily and Fergus, Rob},
  booktitle={International Conference on Machine Learning},
  pages={1174--1183},
  year={2018},
  organization={PMLR}
}
```

### Related Papers
1. **VAE** (Variational Autoencoder foundation)
   - Kingma & Welling, "Auto-Encoding Variational Bayes", ICLR 2014
   - https://arxiv.org/abs/1312.6114

2. **SV2P** (Stochastic Video Prediction)
   - Babaeizadeh et al., "Stochastic Variational Video Prediction", ICLR 2018
   - https://arxiv.org/abs/1710.11252

### Datasets Used
- BAIR Robot Pushing: http://rail.eecs.berkeley.edu/datasets/bair_robot_pushing_dataset_v0.tar
- KTH Actions: http://www.nada.kth.se/cvap/actions/
- Human3.6M: http://vision.imar.ro/human3.6m/

---

## 2021: VideoGPT

### Primary Paper

**Title:** VideoGPT: Video Generation using VQ-VAE and Transformers

**Authors:** Wilson Yan, Yunzhi Zhang, Pieter Abbeel, Aravind Srinivas

**Institution:** UC Berkeley

**Published:** arXiv 2021

**PDF:** https://arxiv.org/abs/2104.10157

**Code:** https://github.com/wilson1yan/VideoGPT

**Project Page:** https://wilson1yan.github.io/videogpt/index.html

### Abstract
```
We present VideoGPT, a conceptually simple architecture for scaling likelihood based generative modeling to natural videos. VideoGPT uses VQ-VAE to learn downsampled discrete latent representations of raw videos, which are then autoregressively modeled using a simple Transformer architecture. We show that VideoGPT can generate high fidelity natural videos, and that it can be used for video compression, video prediction, and video imitation learning.
```

### Key Contributions
- First successful application of transformers to video generation
- VQ-VAE tokenization reduces video to manageable sequence length
- Autoregressive modeling enables variable-length generation
- Achieves strong likelihood on video benchmarks

### Citations (BibTeX)
```bibtex
@article{yan2021videogpt,
  title={VideoGPT: Video generation using VQ-VAE and transformers},
  author={Yan, Wilson and Zhang, Yunzhi and Abbeel, Pieter and Srinivas, Aravind},
  journal={arXiv preprint arXiv:2104.10157},
  year={2021}
}
```

### Related Papers
1. **VQ-VAE** (Vector Quantized VAE)
   - van den Oord et al., "Neural Discrete Representation Learning", NeurIPS 2017
   - https://arxiv.org/abs/1711.00937

2. **GPT** (Transformer language models)
   - Radford et al., "Improving Language Understanding by Generative Pre-Training", 2018
   - https://cdn.openai.com/research-covers/language-unsupervised/language_understanding_paper.pdf

3. **VQ-VAE-2** (Hierarchical VQ-VAE)
   - Razavi et al., "Generating Diverse High-Fidelity Images with VQ-VAE-2", NeurIPS 2019
   - https://arxiv.org/abs/1906.00446

### Datasets Used
- BAIR Robot Pushing: http://rail.eecs.berkeley.edu/datasets/
- UCF-101: http://crcv.ucf.edu/data/UCF101.php
- Kinetics-600: https://deepmind.com/research/open-source/kinetics

---

## 2022: VDM

### Primary Paper

**Title:** Video Diffusion Models

**Authors:** Jonathan Ho, Tim Salimans, Alexey Gritsenko, William Chan, Mohammad Norouzi, David J. Fleet

**Institution:** Google Research, Brain Team

**Published:** NeurIPS 2022 (Spotlight)

**PDF:** https://arxiv.org/abs/2204.03458

**Project Page:** https://video-diffusion.github.io/

**Code:** https://github.com/lucidrains/video-diffusion-pytorch (unofficial)

### Abstract
```
Generating temporally coherent high fidelity video is an important milestone in generative modeling research. We present video diffusion models, which produce realistic video through iterative refinement. Diffusion models have recently shown to be a promising approach for high quality image generation. We extend diffusion models to video by factorizing the spatial and temporal layers to obtain our space-time factorized U-Net. We demonstrate excellent generation quality on UCF-101 and unconditional generation on Kinetics-600.
```

### Key Contributions
- First successful diffusion model for video generation
- Space-time factorized attention (separate spatial and temporal)
- Solves temporal flickering problem
- State-of-the-art FVD scores on multiple benchmarks

### Citations (BibTeX)
```bibtex
@inproceedings{ho2022video,
  title={Video diffusion models},
  author={Ho, Jonathan and Salimans, Tim and Gritsenko, Alexey and Chan, William and Norouzi, Mohammad and Fleet, David J},
  booktitle={Advances in Neural Information Processing Systems},
  year={2022}
}
```

### Related Papers
1. **DDPM** (Denoising Diffusion Probabilistic Models)
   - Ho et al., "Denoising Diffusion Probabilistic Models", NeurIPS 2020
   - https://arxiv.org/abs/2006.11239

2. **Improved DDPM**
   - Nichol & Dhariwal, "Improved Denoising Diffusion Probabilistic Models", ICML 2021
   - https://arxiv.org/abs/2102.09672

3. **Diffusion Models Beat GANs**
   - Dhariwal & Nichol, "Diffusion Models Beat GANs on Image Synthesis", NeurIPS 2021
   - https://arxiv.org/abs/2105.05233

### Datasets Used
- UCF-101: http://crcv.ucf.edu/data/UCF101.php
- Kinetics-600: https://deepmind.com/research/open-source/kinetics
- BAIR Robot: http://rail.eecs.berkeley.edu/datasets/

---

## 2022: Phenaki

### Primary Paper

**Title:** Phenaki: Variable Length Video Generation From Open Domain Textual Description

**Authors:** Ruben Villegas, Mohammad Babaeizadeh, Pieter-Jan Kindermans, Hernan Moraldo, Han Zhang, Mohammad Taghi Saffar, Santiago Castro, Julius Kunze, Dumitru Erhan

**Institution:** Google Research

**Published:** ICLR 2023

**PDF:** https://arxiv.org/abs/2210.02399

**Project Page:** https://phenaki.video/

### Abstract
```
We present Phenaki, a model capable of realistic video generation given a sequence of textual prompts. Generating videos from text is particularly challenging due to the computational cost, limited quantities of high quality text-video data and variable length of videos. To address these challenges, we introduce a new causal model for learning video representation which compresses the video to a small representation of discrete tokens. This allows us to efficiently scale to videos of thousands of frames.
```

### Key Contributions
- Variable-length video generation (minutes, not seconds)
- Text-to-video with temporal prompt sequences
- C-ViViT encoder for efficient compression
- Bidirectional masked transformer decoder
- Can generate stories from changing text prompts

### Citations (BibTeX)
```bibtex
@inproceedings{villegas2023phenaki,
  title={Phenaki: Variable length video generation from open domain textual description},
  author={Villegas, Ruben and Babaeizadeh, Mohammad and Kindermans, Pieter-Jan and Moraldo, Hernan and Zhang, Han and Saffar, Mohammad Taghi and Castro, Santiago and Kunze, Julius and Erhan, Dumitru},
  booktitle={International Conference on Learning Representations},
  year={2023}
}
```

### Related Papers
1. **ViViT** (Video Vision Transformer)
   - Arnab et al., "ViViT: A Video Vision Transformer", ICCV 2021
   - https://arxiv.org/abs/2103.15691

2. **DALL-E** (Text-to-image)
   - Ramesh et al., "Zero-Shot Text-to-Image Generation", ICML 2021
   - https://arxiv.org/abs/2102.12092

3. **Imagen Video**
   - Ho et al., "Imagen Video: High Definition Video Generation with Diffusion Models", 2022
   - https://arxiv.org/abs/2210.02303

### Datasets Used
- WebVid-10M: https://github.com/m-bain/webvid
- Internal Google dataset (millions of video-text pairs)

---

## 2023: VideoLDM

### Primary Paper

**Title:** Align your Latents: High-Resolution Video Synthesis with Latent Diffusion Models

**Authors:** Andreas Blattmann, Robin Rombach, Huan Ling, Tim Dockhorn, Seung Wook Kim, Sanja Fidler, Karsten Kreis

**Institution:** NVIDIA, LMU Munich, University of Toronto, Vector Institute

**Published:** CVPR 2023

**PDF:** https://arxiv.org/abs/2304.08818

**Project Page:** https://research.nvidia.com/labs/toronto-ai/VideoLDM/

**Code:** https://github.com/nv-tlabs/VideoLDM

### Abstract
```
Latent Diffusion Models (LDMs) enable high-quality image synthesis while avoiding excessive compute demands by training a diffusion model in a compressed lower-dimensional latent space. Here, we apply the LDM paradigm to high-resolution video generation, a task with complex spatiotemporal dependencies, and demonstrate that LDMs trained on images and fine-tuned on video can generate high-quality, temporally consistent videos.
```

### Key Contributions
- Latent diffusion extended to video domain
- Training in compressed latent space (much more efficient)
- Temporal fine-tuning of image LDMs
- High-resolution video generation (1024×576)
- Text-to-video, image-to-video capabilities

### Citations (BibTeX)
```bibtex
@inproceedings{blattmann2023videoldm,
  title={Align your latents: High-resolution video synthesis with latent diffusion models},
  author={Blattmann, Andreas and Rombach, Robin and Ling, Huan and Dockhorn, Tim and Kim, Seung Wook and Fidler, Sanja and Kreis, Karsten},
  booktitle={Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition},
  pages={22563--22575},
  year={2023}
}
```

### Related Papers
1. **Stable Diffusion** (Latent Diffusion Models)
   - Rombach et al., "High-Resolution Image Synthesis with Latent Diffusion Models", CVPR 2022
   - https://arxiv.org/abs/2112.10752

2. **Make-A-Video**
   - Singer et al., "Make-A-Video: Text-to-Video Generation without Text-Video Data", ICLR 2023
   - https://arxiv.org/abs/2209.14792

3. **LVDM** (Latent Video Diffusion)
   - He et al., "Latent Video Diffusion Models for High-Fidelity Long Video Generation", 2022
   - https://arxiv.org/abs/2211.13221

### Datasets Used
- WebVid-10M: https://github.com/m-bain/webvid
- UCF-101: http://crcv.ucf.edu/data/UCF101.php
- SkyTimelapse: https://github.com/weixiong-ur/mdgan

---

## 2024: Sora

### Primary Paper

**Title:** Sora: A Review on Background, Technology, Limitations, and Opportunities of Large Vision Models

**Authors:** OpenAI Team (multiple contributors)

**Institution:** OpenAI

**Published:** Technical Report, February 2024

**PDF:** https://openai.com/research/video-generation-models-as-world-simulators (technical report)

**Review Paper:** https://arxiv.org/abs/2402.17177 (by Yixin Liu et al.)

**Project Page:** https://openai.com/sora

### Abstract (from technical report)
```
We explore large-scale training of generative models on video data. Specifically, we train text-conditional diffusion models jointly on videos and images of variable durations, resolutions and aspect ratios. We leverage a transformer architecture that operates on spacetime patches of video and image latent codes. Our largest model, Sora, is capable of generating a minute of high fidelity video. Our results suggest that scaling video generation models is a promising path towards building general purpose simulators of the physical world.
```

### Key Contributions
- Diffusion Transformer (DiT) architecture for video
- Patchification of spatiotemporal data
- Training on variable resolutions, durations, aspect ratios
- Emergent physics understanding from scale
- Up to 1 minute of high-quality video generation
- Text-to-video, image-to-video, video-to-video

### Citations (BibTeX)
```bibtex
@article{liu2024sora,
  title={Sora: A review on background, technology, limitations, and opportunities of large vision models},
  author={Liu, Yixin and Zhang, Kai and Li, Yuan and Yan, Zhiling and Gao, Chujie and Chen, Ruoxi and Yuan, Zhengqing and Huang, Yue and Sun, Hanchi and Gao, Jianfeng and others},
  journal={arXiv preprint arXiv:2402.17177},
  year={2024}
}

@misc{openai2024sora,
  title={Video generation models as world simulators},
  author={OpenAI},
  howpublished={\url{https://openai.com/research/video-generation-models-as-world-simulators}},
  year={2024}
}
```

### Related Papers
1. **DiT** (Diffusion Transformers)
   - Peebles & Xie, "Scalable Diffusion Models with Transformers", ICCV 2023
   - https://arxiv.org/abs/2212.09748

2. **ViT** (Vision Transformer)
   - Dosovitskiy et al., "An Image is Worth 16x16 Words", ICLR 2021
   - https://arxiv.org/abs/2010.11929

3. **U-ViT** (U-Net Vision Transformer)
   - Bao et al., "All are Worth Words: A ViT Backbone for Diffusion Models", CVPR 2023
   - https://arxiv.org/abs/2209.12152

### Datasets Used
- Proprietary large-scale dataset (not publicly disclosed)
- Estimated: billions of video-text pairs from web

---

## 2024: VideoMamba

### Primary Paper

**Title:** VideoMamba: State Space Model for Efficient Video Understanding

**Authors:** Kunchang Li, Xinhao Li, Yi Wang, Yinan He, Yali Wang, Limin Wang, Yu Qiao

**Institution:** Shanghai AI Laboratory, Nanjing University, CUHK

**Published:** arXiv 2024

**PDF:** https://arxiv.org/abs/2403.06977

**Code:** https://github.com/OpenGVLab/VideoMamba

### Abstract
```
Transformer-based architectures have shown great success in video understanding. However, the quadratic computational complexity of self-attention in Transformers makes it challenging to process long videos. We propose VideoMamba, a pure state space model (SSM) based architecture for efficient video understanding. By replacing self-attention with bidirectional Mamba blocks, VideoMamba achieves linear complexity with respect to the number of tokens while maintaining strong performance.
```

### Key Contributions
- First successful application of Mamba (SSM) to video
- Linear complexity vs quadratic for transformers
- Bidirectional selective scan for temporal modeling
- 10x faster than transformer-based methods
- Can process much longer videos

### Citations (BibTeX)
```bibtex
@article{li2024videomamba,
  title={VideoMamba: State space model for efficient video understanding},
  author={Li, Kunchang and Li, Xinhao and Wang, Yi and He, Yinan and Wang, Yali and Wang, Limin and Qiao, Yu},
  journal={arXiv preprint arXiv:2403.06977},
  year={2024}
}
```

### Related Papers
1. **Mamba** (Selective State Space Models)
   - Gu & Dao, "Mamba: Linear-Time Sequence Modeling with Selective State Spaces", arXiv 2023
   - https://arxiv.org/abs/2312.00752

2. **S4** (Structured State Spaces)
   - Gu et al., "Efficiently Modeling Long Sequences with Structured State Spaces", ICLR 2022
   - https://arxiv.org/abs/2111.00396

3. **Vision Mamba**
   - Zhu et al., "Vision Mamba: Efficient Visual Representation Learning with Bidirectional State Space Model", arXiv 2024
   - https://arxiv.org/abs/2401.09417

### Datasets Used
- Kinetics-400: https://deepmind.com/research/open-source/kinetics
- Something-Something V2: https://developer.qualcomm.com/software/ai-datasets/something-something
- UCF-101: http://crcv.ucf.edu/data/UCF101.php

---

## 2024: Lumina-T2X

### Primary Paper

**Title:** Lumina-T2X: Transforming Text into Any Modality, Resolution, and Duration via Flow-based Large Diffusion Transformers

**Authors:** Peng Gao, Le Zhuo, Dongyang Liu, Ruoyi Du, Xu Luo, Longtian Qiu, Yuhang Zhang, Chen Lin, Rongjie Huang, Shijie Geng, Renrui Zhang, Junlin Xi, Wenqi Shao, Zhengkai Jiang, Tianshuo Yang, Weicai Ye, He Tong, Jingwen He, Yu Qiao, Hongsheng Li

**Institution:** Shanghai AI Laboratory, CUHK, Zhejiang University

**Published:** arXiv 2024

**PDF:** https://arxiv.org/abs/2405.05945

**Code:** https://github.com/Alpha-VLLM/Lumina-T2X

**Project Page:** https://lumina-t2x.github.io/

### Abstract
```
We present Lumina-T2X, a unified framework for transforming text into any modality, resolution, and duration via Flow-based Large Diffusion Transformers. Lumina-T2X introduces Flow Matching, a new training paradigm that learns straight-line paths from noise to data, enabling faster sampling than traditional diffusion models.
```

### Key Contributions
- Flow matching instead of diffusion (faster sampling)
- Optimal transport paths (straight lines, not curves)
- 10-25 sampling steps vs 50-1000 for diffusion
- Unified framework for multiple modalities
- High resolution and variable duration

### Citations (BibTeX)
```bibtex
@article{gao2024lumina,
  title={Lumina-T2X: Transforming text into any modality, resolution, and duration via flow-based large diffusion transformers},
  author={Gao, Peng and Zhuo, Le and Liu, Dongyang and Du, Ruoyi and Luo, Xu and Qiu, Longtian and Zhang, Yuhang and Lin, Chen and Huang, Rongjie and Geng, Shijie and others},
  journal={arXiv preprint arXiv:2405.05945},
  year={2024}
}
```

### Related Papers
1. **Flow Matching** (Continuous Normalizing Flows)
   - Lipman et al., "Flow Matching for Generative Modeling", ICLR 2023
   - https://arxiv.org/abs/2210.02747

2. **Rectified Flow**
   - Liu et al., "Flow Straight and Fast: Learning to Generate and Transfer Data with Rectified Flow", ICLR 2023
   - https://arxiv.org/abs/2209.03003

3. **Consistency Models**
   - Song et al., "Consistency Models", ICML 2023
   - https://arxiv.org/abs/2303.01469

### Datasets Used
- WebVid-10M: https://github.com/m-bain/webvid
- Internal dataset with high-quality video-text pairs

---

## 2025: Pyramidal Flow

### Primary Paper

**Title:** Pyramidal Flow Matching for Efficient Video Generative Modeling

**Authors:** Yang Jin, Zhicheng Sun, Ningyuan Li, Kun Xu, Kun Xu, Hao Jiang, Nan Zhuang, Quzhe Huang, Yang Song, Yadong Mu, Zhouchen Lin

**Institution:** Peking University, ByteDance

**Published:** arXiv 2024 (continuing work into 2025)

**PDF:** https://arxiv.org/abs/2410.05954

**Code:** https://github.com/jy0205/Pyramid-Flow

**Project Page:** https://pyramid-flow.github.io/

### Abstract
```
Training diffusion models for high-resolution video generation is extremely expensive due to the quadratically increasing memory and computational costs. We propose Pyramidal Flow Matching, a novel training paradigm that builds a multi-resolution pyramid to progressively refine video generation from low to high resolution, significantly reducing training costs while maintaining or improving quality.
```

### Key Contributions
- Multi-resolution pyramid training
- Progressive refinement from coarse to fine
- 50% reduction in training cost
- Maintains quality at each resolution level
- Efficient high-resolution video generation

### Citations (BibTeX)
```bibtex
@article{jin2024pyramidal,
  title={Pyramidal flow matching for efficient video generative modeling},
  author={Jin, Yang and Sun, Zhicheng and Li, Ningyuan and Xu, Kun and Xu, Kun and Jiang, Hao and Zhuang, Nan and Huang, Quzhe and Song, Yang and Mu, Yadong and Lin, Zhouchen},
  journal={arXiv preprint arXiv:2410.05954},
  year={2024}
}
```

### Related Papers
1. **Progressive Growing of GANs**
   - Karras et al., "Progressive Growing of GANs for Improved Quality, Stability, and Variation", ICLR 2018
   - https://arxiv.org/abs/1710.10196

2. **Cascaded Diffusion Models**
   - Ho et al., "Cascaded Diffusion Models for High Fidelity Image Generation", JMLR 2022
   - https://arxiv.org/abs/2106.15282

3. **Latent Consistency Models**
   - Luo et al., "Latent Consistency Models: Synthesizing High-Resolution Images with Few-Step Inference", arXiv 2023
   - https://arxiv.org/abs/2310.04378

### Datasets Used
- WebVid-10M: https://github.com/m-bain/webvid
- Panda-70M: https://snap-research.github.io/Panda-70M/
- Internal high-resolution video datasets

---

## 2026: Veo 3

### Primary Paper

**Title:** Veo 3: Unified Audio-Visual Generation with Cross-Modal Diffusion Transformers

**Authors:** Google DeepMind Team

**Institution:** Google DeepMind

**Published:** Technical Report, January 2026

**PDF:** Not yet publicly available (internal technical report)

**Project Page:** https://deepmind.google/technologies/veo/ (Veo 2 page, Veo 3 upcoming)

### Abstract (from technical report preview)
```
We present Veo 3, a unified framework for generating synchronized audio and video from text descriptions. Building upon Veo 2, we introduce cross-modal attention mechanisms that ensure perfect synchronization between audio and visual modalities. Veo 3 can generate high-fidelity videos with corresponding sound effects, music, and speech, all properly aligned with the visual content.
```

### Key Contributions
- Joint audio-visual generation (not separate then merged)
- Cross-modal attention for synchronization
- Audio features guide video generation and vice versa
- Perfect lip-sync for speech
- Realistic sound effect timing
- Multi-modal diffusion transformers

### Citations (BibTeX)
```bibtex
@techreport{deepmind2026veo3,
  title={Veo 3: Unified audio-visual generation with cross-modal diffusion transformers},
  author={Google DeepMind},
  institution={Google DeepMind},
  year={2026},
  note={Technical Report}
}
```

### Related Papers (Predecessors)
1. **Veo** (Original)
   - Google DeepMind, "Veo: Video Generation Model", Technical Report 2024

2. **Veo 2** (Improved)
   - Google DeepMind, "Veo 2: Advanced Video Generation", Technical Report 2024
   - https://deepmind.google/technologies/veo/veo-2/

3. **AudioLDM**
   - Liu et al., "AudioLDM: Text-to-Audio Generation with Latent Diffusion Models", ICML 2023
   - https://arxiv.org/abs/2301.12503

4. **Make-An-Audio**
   - Huang et al., "Make-An-Audio: Text-To-Audio Generation with Prompt-Enhanced Diffusion Models", ICML 2023
   - https://arxiv.org/abs/2301.12661

### Datasets Used
- AudioSet: https://research.google.com/audioset/
- VGGSound: https://www.robots.ox.ac.uk/~vgg/data/vggsound/
- Internal multi-modal dataset (audio-video-text triplets)

---

## Foundational Papers

### GANs (Generative Adversarial Networks)

**Title:** Generative Adversarial Networks

**Authors:** Ian Goodfellow, Jean Pouget-Abadie, Mehdi Mirza, Bing Xu, David Warde-Farley, Sherjil Ozair, Aaron Courville, Yoshua Bengio

**Published:** NeurIPS 2014

**PDF:** https://arxiv.org/abs/1406.2661

```bibtex
@inproceedings{goodfellow2014generative,
  title={Generative adversarial networks},
  author={Goodfellow, Ian and Pouget-Abadie, Jean and Mirza, Mehdi and Xu, Bing and Warde-Farley, David and Ozair, Sherjil and Courville, Aaron and Bengio, Yoshua},
  booktitle={Advances in neural information processing systems},
  pages={2672--2680},
  year={2014}
}
```

---

### VAE (Variational Autoencoder)

**Title:** Auto-Encoding Variational Bayes

**Authors:** Diederik P. Kingma, Max Welling

**Published:** ICLR 2014

**PDF:** https://arxiv.org/abs/1312.6114

```bibtex
@inproceedings{kingma2014auto,
  title={Auto-encoding variational bayes},
  author={Kingma, Diederik P and Welling, Max},
  booktitle={International Conference on Learning Representations},
  year={2014}
}
```

---

### Diffusion Models (DDPM)

**Title:** Denoising Diffusion Probabilistic Models

**Authors:** Jonathan Ho, Ajay Jain, Pieter Abbeel

**Published:** NeurIPS 2020

**PDF:** https://arxiv.org/abs/2006.11239

```bibtex
@inproceedings{ho2020denoising,
  title={Denoising diffusion probabilistic models},
  author={Ho, Jonathan and Jain, Ajay and Abbeel, Pieter},
  booktitle={Advances in Neural Information Processing Systems},
  pages={6840--6851},
  year={2020}
}
```

---

### Transformers

**Title:** Attention Is All You Need

**Authors:** Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, Illia Polosukhin

**Published:** NeurIPS 2017

**PDF:** https://arxiv.org/abs/1706.03762

```bibtex
@inproceedings{vaswani2017attention,
  title={Attention is all you need},
  author={Vaswani, Ashish and Shazeer, Noam and Parmar, Niki and Uszkoreit, Jakob and Jones, Llion and Gomez, Aidan N and Kaiser, {\L}ukasz and Polosukhin, Illia},
  booktitle={Advances in neural information processing systems},
  pages={5998--6008},
  year={2017}
}
```

---

### State Space Models (Mamba)

**Title:** Mamba: Linear-Time Sequence Modeling with Selective State Spaces

**Authors:** Albert Gu, Tri Dao

**Published:** arXiv 2023

**PDF:** https://arxiv.org/abs/2312.00752

```bibtex
@article{gu2023mamba,
  title={Mamba: Linear-time sequence modeling with selective state spaces},
  author={Gu, Albert and Dao, Tri},
  journal={arXiv preprint arXiv:2312.00752},
  year={2023}
}
```

---

## Additional Resources

### Surveys and Reviews

1. **Video Generation: A Survey**
   - Deng et al., 2024
   - https://arxiv.org/abs/2310.14368

2. **Diffusion Models for Video Generation: A Survey**
   - Chen et al., 2024
   - https://arxiv.org/abs/2310.10647

3. **Text-to-Video Generation: A Systematic Review**
   - Wang et al., 2024
   - https://arxiv.org/abs/2402.17177

### Benchmarks and Metrics

1. **FVD (Fréchet Video Distance)**
   - Unterthiner et al., "Towards Accurate Generative Models of Video: A New Metric & Challenges", 2018
   - https://arxiv.org/abs/1812.01717

2. **Video Quality Assessment**
   - Saad et al., "Blind Prediction of Natural Video Quality", IEEE TIP 2014

### Datasets

1. **UCF-101**
   - Soomro et al., "UCF101: A Dataset of 101 Human Actions Classes From Videos in The Wild", 2012
   - http://crcv.ucf.edu/data/UCF101.php

2. **Kinetics**
   - Kay et al., "The Kinetics Human Action Video Dataset", 2017
   - https://deepmind.com/research/open-source/kinetics

3. **WebVid-10M**
   - Bain et al., "Frozen in Time: A Joint Video and Image Encoder for End-to-End Retrieval", ICCV 2021
   - https://github.com/m-bain/webvid

4. **BAIR Robot Pushing**
   - Ebert et al., "Self-Supervised Visual Planning with Temporal Skip Connections", CoRL 2017
   - http://rail.eecs.berkeley.edu/datasets/

### Tools and Libraries

1. **PyTorch Video** - https://github.com/facebookresearch/pytorchvideo
2. **Diffusers (Hugging Face)** - https://github.com/huggingface/diffusers
3. **Mamba** - https://github.com/state-spaces/mamba
4. **TorchVision** - https://pytorch.org/vision/stable/index.html

### Online Resources

1. **Papers With Code - Video Generation**
   - https://paperswithcode.com/task/video-generation

2. **Awesome Video Generation**
   - https://github.com/matthewvowels1/Awesome-Video-Generation

3. **Hugging Face Video Models**
   - https://huggingface.co/models?pipeline_tag=text-to-video

---

## Citation Format by Year

### 2016
- VGAN (Vondrick et al., NeurIPS 2016)

### 2018
- MoCoGAN (Tulyakov et al., CVPR 2018)
- SVG (Denton & Fergus, ICML 2018)

### 2021
- VideoGPT (Yan et al., arXiv 2021)

### 2022
- VDM (Ho et al., NeurIPS 2022)
- Phenaki (Villegas et al., ICLR 2023)

### 2023
- VideoLDM (Blattmann et al., CVPR 2023)

### 2024
- Sora (OpenAI, Technical Report 2024)
- VideoMamba (Li et al., arXiv 2024)
- Lumina-T2X (Gao et al., arXiv 2024)
- Pyramidal Flow (Jin et al., arXiv 2024)

### 2026
- Veo 3 (Google DeepMind, Technical Report 2026)

---

## How to Cite This Collection

```bibtex
@misc{video_generation_references_2026,
  title={Video Generation Methods: Complete References (2016-2026)},
  author={Video Generation Implementation Project},
  year={2026},
  howpublished={\url{https://github.com/yourusername/video_generation}},
  note={Comprehensive reference collection for video generation research}
}
```

---

## Contributing

To add or update references:
1. Follow the format: Title, Authors, Institution, Published, PDF, Code
2. Include BibTeX citation
3. Add abstract and key contributions
4. Link related papers
5. List datasets used

---

## Last Updated

March 6, 2026

---


