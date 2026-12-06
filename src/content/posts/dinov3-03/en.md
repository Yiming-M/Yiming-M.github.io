---
title: "DINOv3 Under the Hood (3): Related Work on Vision Foundation Models"
description: "A survey of the vision foundation model literature cited in the DINOv3 paper."
date: 2026-12-06
updated: 2026-12-06
series: "DINOv3 Under the Hood"
series_order: 3
tags:
  - ai/deep-learning
  - ai/computer-vision
  - ai/self-supervised-learning/DINOv3
slug: "dinov3-03"
publish: true
source: "随笔/手撕 DINOv3/手撕 DINOv3 ：03 – 视觉基础模型相关文献.md"
---

Look back at the rise of vision foundation models, and you'll notice nobody set out chasing self-supervised learning on day one. If anything, the early story was one big happy accident: everyone was just trying to climb image-classification leaderboards on big labelled datasets, only to stumble on a surprise — **the internal features a model picks up along the way can be lifted out and put to work on detection, segmentation and all sorts of unrelated vision tasks.**

That changed CV's ambitions for good. Hand-crafting a bespoke model for every task was out; the new goal was a Swiss-Army-knife visual representation that worked everywhere. From there, the field went into overdrive, pushing **network architecture, data scale, weakly supervised image–text alignment, multimodal pre-training and pure visual self-supervision** to the limit, one after another.

## Supervised pre-training | Come for classification, leave with "general-purpose representations"

The idea of deep visual features as a general-purpose foundation begins with the 2012 watershed that wiped the floor with traditional hand-crafted features (SIFT, HOG and friends):

- **[[(2012 NeurIPS) ImageNet Classification with Deep Convolutional Neural Networks|AlexNet]]** kicked down the door to the deep learning revolution. On the surface, it simply used a deep convolutional neural network to blow the competition away on 1000-class ImageNet classification. What mattered far more was how it got there: to tell those 1000 classes apart, end-to-end training forced the network to grow its own feature hierarchy — from low-level edges and textures, to mid-level object parts, up to high-level semantics. Over a decade of hand-tuned CV feature engineering became a museum piece overnight.
- **[[(2009 CVPR) ImageNet A Large-Scale Hierarchical Image Database|ImageNet]]** and **[[(2015 IJCV) ImageNet Large Scale Visual Recognition Challenge|ILSVRC]]** were the real power behind the throne. ImageNet used WordNet's semantic tree to build a class taxonomy for a huge collection of images, while ILSVRC turned the now-famous **ImageNet-1K** (roughly 1.28 million training images across 1000 classes) into the standardised entrance exam the entire field had to sit. Without that shared, large-scale benchmark, the architecture arms race that followed could never have got off the ground.
- **[[(2014 CVPR) Learning and Transferring Mid-Level Image Representations using Convolutional Neural Networks|CNN Transfer Learning]]** was the paper that finally made the leap from "classifier" to "vision foundation model" explicit. The authors took an ImageNet-trained AlexNet, **froze its convolutional layers solid**, carried the learned mid-level features over, and slapped a few lightweight adaptation layers on top — and proceeded to crush object classification and localisation on benchmarks like PASCAL VOC. That single paper laid down the founding creed of vision foundation models: **what a model trains on during pre-training and what you actually use it for downstream don't have to be the same task at all.**

```ad-rem
title: 🍉 Easter egg: Maxime Oquab
collapse: closed
Glance at the first author of that 2014 CVPR paper: **Maxime Oquab**. Yep — the very same co-first and corresponding author behind DINOv2 and DINOv3 eleven years later! Over a decade of twists and turns, the Paris crew went from "freeze AlexNet and transfer" to "freeze a 7B DINOv3 and sweep the board". Citing your own eleven-year-old paper in your new one: easily the finest boomerang in academia.
```

Once "pre-trained classifier = general-purpose feature extractor" was proven to work, the community dived into a pure **backbone architecture arms race**: how do you make CNNs deeper and more expressive?

- **[[(2015 ICLR) Very Deep Convolutional Networks for Large-Scale Image Recognition|VGG]]** pushed the minimalist aesthetic of "just stack tiny kernels" to its logical conclusion. Rather than lugging around clunky big filters, keep stacking stride-1 $3\times 3$ convolutions: two $3\times 3$ layers match the theoretical receptive field of a single $5\times 5$, yet with $C$ channels throughout, the weight count drops from $25C^2$ to $18C^2$ (ignoring biases) — and you get an extra non-linear activation in between on the house. Fewer parameters, richer expressivity, and network depths pushed comfortably into the teens.
- **[[(2015 CVPR) Going Deeper with Convolutions|GoogLeNet]]** took a cannier, "go wide" approach. If you don't know how big the objects in the frame will be, **run several kernel sizes and a pooling branch in parallel** inside each Inception Module, then concatenate them along the channel dimension — small kernels catch fine detail, big ones take in global context, why choose? To stop all those parallel branches from blowing up the compute budget, it also had the foresight to pack in plenty of $1\times 1$ convolutions as bottlenecks for channel reduction, keeping parameters and FLOPs firmly in check.
- **[[(2016 CVPR) Deep Residual Learning for Image Recognition|ResNet]]** ended the "deeper means harder to train" nightmare in a single stroke. Back then, everyone had slammed into a baffling **degradation problem**: even with BatchNorm keeping gradients well-behaved, simply stacking more layers made the *training error* go up instead of down, showing that stacked non-linear layers struggled to learn even the trivial identity mapping ("do nothing, just pass the input through"). ResNet's fix is so clean it makes you wonder why nobody thought of it sooner: instead of forcing the network to fit the target mapping $H(x)$ head-on, have it learn the residual $F(x)=H(x)-x$, and output via a skip connection:
  $$y = x + F(x)$$

  If a layer has nothing useful to add, the optimiser can simply push $F(x)$ towards zero, letting the original signal sail through the shortcut unobstructed. That single trick didn't just unlock CNNs hundreds of layers deep — as the "residual connection", it became a non-negotiable building block for the entire Transformer era that followed.

## Scaling | Deep pockets, brute-force miracles and the underdogs' scrappy comeback

Once ResNet and its successors had pushed depth and capacity far enough, an awkward reality hit everyone in the face: **the training set is still ImageNet's one-million-odd images — if you keep piling on parameters, won't the model overfit beyond all recognition?**

The answer: scale data and models together. And so CV entered the scaling era — which quietly turned into a gripping two-front cold war. On one side sat Google, armed with its private **JFT** gold mine, brute-forcing its way to breakthroughs; on the other were the JFT-less labs (Meta FAIR above all), racking their brains to fight back with semi-supervision and wizard-level training recipes.

### The CNN's final push at scale: massive noisy labels and pseudo-labels

- **[[(2017 ICCV) Revisiting Unreasonable Effectiveness of Data in Deep Learning Era|JFT-300M]]** was the first time Google showed its hand: an internal stash of roughly 300 million images with noisy multi-labels spanning tens of thousands of classes. Pre-training CNNs across different dataset sizes and transferring them to classification, detection and segmentation yielded a takeaway that was as thrilling as it was expensive: **even when labels are nowhere near as clean as ImageNet's and riddled with automatic noise, downstream performance still climbs steadily — logarithmically — with data scale.** Hate to admit it, but throwing more data at the problem really works.
- **[[(2020 ECCV) Big Transfer (BiT) General Visual Representation Learning|BiT]]** took the "pure supervision + brute force" recipe to its peak on CNNs. It scaled [[(2016 ECCV) Identity Mappings in Deep Residual Networks|ResNet-v2]] up to ResNet-152x4 across three dataset tiers — ImageNet-1K, ImageNet-21K and JFT-300M — and fixed a nasty engineering trap along the way: BatchNorm tends to misbehave in massive distributed runs and cross-domain transfer, so BiT replaced it wholesale with **Group Normalization + Weight Standardization**, paired with a clean set of downstream fine-tuning rules. No flashy new pretext tasks — just a cold, hard proof that **with enough data and a big enough model, plain-vanilla supervised pre-training can yield top-tier general-purpose representations.**

Of course, not every lab has 300 million labelled images sitting in its back pocket. No private gold mine? Meta FAIR (with our old friend **Hervé Jégou** as second author once again) decided to fight fire with fire — letting an existing classifier label wild images on its own:

- **[[(2019 arXiv) Billion-scale semi-supervised learning for image classification|Billion-scale Semi-Supervised Learning]]** pulled off a slick Teacher–Student semi-supervised bootstrap. First, train a Teacher on ImageNet and send it sweeping through roughly a billion unlabelled web images; next, keep the Top-$K$ highest-confidence images per class (protecting quality while preventing runaway class imbalance), train a larger Student from scratch on those pseudo-labels, and finish with a round of fine-tuning back on labelled ImageNet. If the Teacher reckons some wild photo is 80% likely to be a `cat`, into the Student's training pool it goes. It was a clever way to squeeze supervision out of a billion unlabelled images, but the ceiling was plain to see: **whatever concepts the Student picks up, it can never break out of the Teacher's closed-vocabulary box.**

### Transformers cross over and take charge: from "data-hungry monster" to 22 billion parameters

Once datasets crossed the hundred-million mark, CV could hold out no longer and began borrowing the Transformer that was taking NLP by storm next door.

- **[[(2021 ICLR) An Image is Worth 16x16 Words Transformers for Image Recognition at Scale|ViT]]** pulled off a minimalist move that rewrote vision history: dice an image into fixed-size patches like a block of tofu (say, a $224\times 224$ image chopped into 196 pieces of $16\times 16$), linearly project them into a token sequence, tack on positional embeddings and a `[CLS]` token, and feed the lot, untouched, into a standard Transformer Encoder for classification. Unlike CNNs, ViT comes with none of the built-in **visual inductive biases** like local receptive fields or translation equivariance; self-attention has to learn global patch relationships from scratch. That made the original ViT a notoriously fussy eater: on ImageNet-1K alone, ResNet ran circles around it; only when stuffed to the gills on JFT-300M could it turn the tables on CNNs and take off.

Watching Google pull yet another rabbit out of the JFT hat didn't sit well with the JFT-less crowd — as the DINOv3 paper itself grumbles under its breath, "without JFT, getting the original ViT to the same level took an awful lot of effort". Leading the counter-attack, once again, was FAIR Paris (the familiar crew of Touvron, Massa, Jégou and co.):

- **[[(2021 ICML) Training data-efficient image transformers & distillation through attention|DeiT]]** showed that ViT doesn't need JFT to fly on plain ImageNet-1K. On one side, it dialled data augmentation, regularisation and optimisation up to eleven; on the other, it introduced a clever **Distillation Token** — adding an extra learnable `[DIST]` token alongside `[CLS]` and the patch tokens, so `[CLS]` dutifully learns the ground-truth labels while `[DIST]` mimics the predictions of an off-the-shelf CNN teacher (such as [[(2020 CVPR) Designing Network Design Spaces|RegNetY]]). Better still, the authors found that **hard-label distillation** — taking the teacher's argmax class — beat soft distillation. In effect, they hired a private CNN tutor for the clueless ViT to spoon-feed it local inductive biases.
- **[[(2022 ECCV) DeiT III Revenge of the ViT|DeiT III]]** went all in on "the revenge of the ViT": it ditched the CNN teacher and the distillation token altogether, switched to binary cross-entropy (BCE) loss, the stripped-back 3-Augment scheme and LayerScale, and pushed performance up another notch with a recipe that actually suited a Transformer's temperament. Case closed: early ViTs didn't flop on small and medium datasets just for lack of data — people were still forcing an outdated CNN playbook onto Transformers.

Meanwhile, with the architectural ceiling blown wide open, Google's heavy-industry scaling machine roared on at full throttle:

- **[[(2022 CVPR) Scaling Vision Transformers|Scaling ViT]]** mapped out the scaling laws linking parameters, data and compute, expanded the dataset to **JFT-3B** (3 billion images), and along the way built a 1.8–2-billion-parameter behemoth, **ViT-G** (roughly 1.84B in the backbone), complete with a memory-saving modified Adafactor optimiser and a multihead attention pooling (MAP) head. The roadmap couldn't be clearer: stop agonising over bespoke architectures for every task, and just keep scaling one general-purpose Transformer.
- **[[(2023 ICML) Scaling Vision Transformers to 22 Billion Parameters|ViT-22B]]** then pushed purely supervised vision models to a jaw-dropping **22 billion parameters** (fed on **JFT-4B**). Once you cross into tens of billions of parameters, a standard Transformer's attention logits are one bad step away from blowing up and crashing the run; the authors brought in **Query-Key Normalization (QK-Norm)** to keep divergence in check and borrowed parallel Transformer blocks for hardware throughput, proving flat out that vision Transformers can cash in on the tens-of-billions-of-parameters dividend too.

By this point, the "first highway" of vision foundation models had reached the end of the tarmac: bigger Transformer + bigger labelled dataset = stronger general-purpose representations.

Yet an unmistakable dead end loomed ahead: **if pre-training always depends on humans defining a class taxonomy and labelling images by hand (or semi-automatically), this road will forever hit a ceiling set by annotation costs and closed vocabularies.** To truly take the brakes off data scale, you need supervision without human labellers — and so the whole field turned, as one, to the free "captions" strewn across the internet.

## Weakly supervised learning | Natural language as an unpaid intern

If paying humans to slog through labelling images burns too much cash, why not tap the "free annotations" already sitting online? Every day, countless people upload photos and casually attach descriptions, comments and hashtags. That wild text is messy, off-topic and noisy, sure — but it's free, virtually bottomless, and naturally packed with semantics.

**Weakly-Supervised Learning (WSL)** makes a shrewd bet: with ready-made image–text data lying everywhere, why build your own labelling factory from scratch?

### From "bags of words" to "phrases": early experiments with text as labels

Funnily enough, the early pioneers who got real mileage out of "wild text" were, without exception, **FAIR**'s own crew (led by Armand Joulin and Laurens van der Maaten):

- **[[(2016 ECCV) Learning Visual Features from Large Weakly Supervised Data|Bag-of-Words Visual Pretraining]]** tested the waters on roughly 100 million Flickr images and captions from YFCC100M. Take the caption `A black cat sleeps on the sofa.` — it shreds the sentence into a loose bag of words (`black`, `cat`, `sleeps`, `sofa`) and asks a CNN to guess them as a multi-label classification problem. Grammar? Word order? Couldn't care less. Captions routinely miss details or don't match the image at all, yet with enough data, the model still fishes surprisingly solid visual features out of image–word co-occurrence.
- **[[(2017 ICCV) Learning Visual N-Grams from Web Data|Visual N-Grams]]** quickly spotted a glaring flaw in the bag-of-words idea: if a photo contains both a black cat and a white dog, predicting four loose words — `black`, `white`, `cat`, `dog` — leaves you with no clue which is black and which is white. So it upgraded the targets to phrases like `black cat` and `white dog` that preserve local word order, borrowing n-gram smoothing from language modelling as a safety net for rare or unseen phrases. More importantly, back in 2017 it already demonstrated **zero-shot transfer from natural-language phrases**, making it the spiritual ancestor of CLIP's zero-shot sensation a few years later (OpenAI even brought it back as a historical baseline in the CLIP paper).

### The hashtag craze: brute force meets billions of Instagram posts

If a hundred million Flickr photos worked this well, Facebook (Meta) — sitting atop the mother lode that is Instagram — wasn't going to sit on its hands:

- **[[(2018 ECCV) Exploring the Limits of Weakly Supervised Pretraining|Hashtag Supervision]]** cranked the scale up to an eye-watering **3.5 billion Instagram images** (IG-3.5B-17k), feeding users' casual `#cat`, `#pet` and `#cute` tags into [[(2017 CVPR) Aggregated Residual Transformations for Deep Neural Networks|ResNeXt]] as supervision. To cope with the brutal Zipfian long tail of wild tags, the authors pulled out three tricks: merging synonyms via WordNet, resampling to boost exposure for rare concepts, and a remarkably handy loss tweak — if an image has $k$ valid tags, assign each a target probability of $1/k$ (and 0 elsewhere) and fit it with softmax cross-entropy, which easily outperformed standard multi-label binary cross-entropy.
- **[[(2022 CVPR) Revisiting Weakly Supervised Pre-Training of Visual Perception Models|SWAG]]** (Supervised Weakly through hashtAGs) arrived four years later as a modernised remaster. Keeping the uniform-target cross-entropy and long-tail resampling recipe, it expanded the pool to roughly **3.6 billion images and 27k–28k canonical hashtags**, and swapped the backbones over to **RegNetY and ViT**. Even in the Transformer era, billions of Instagram posts still packed a ridiculous punch for transfer learning.

Still, whether predicting bags of words, phrases or hashtags, every approach in this family was still stuffing text into a **closed, fixed list of classes**. Text never really got contextual representations of its own — until two-tower contrastive learning flipped the table.

### Image–text contrastive learning: ALIGN, CLIP and the two-tower triumph

If you can encode images and encode text too, why force a vision model to memorise tens of thousands of fixed entries by rote? **Why not train an Image Encoder and a Text Encoder side by side, and let them spot their matches across a shared feature space?**

- **[[(2021 ICML) Scaling Up Visual and Vision-Language Representation Learning With Noisy Text Supervision|ALIGN]]** was classic Google brute force: skipping careful curation, it scooped up roughly **1.8 billion** noisy raw alt-text image–text pairs from the web and paired **[[(2019 ICML) EfficientNet Rethinking Model Scaling for Convolutional Neural Networks|EfficientNet]] + BERT** for two-tower contrastive learning — pull matching pairs together, push mismatches apart. Its verdict was blunt: **throw enough data at the model, and scale alone will steamroll the text noise.**
- **[[(2021 ICML) Learning Transferable Visual Models From Natural Language Supervision|CLIP]]** was the spark that lit the multimodal era. OpenAI assembled 400 million curated image–text pairs (WIT) and traded the old, thankless job of generating captions word by word for a looser objective: matching images to their captions within a batch. That single switch **boosted zero-shot transfer training efficiency by 4 to 10 times**.
	How does the maths actually work? Suppose a batch has $B=3$ image–text pairs:
	- cat image $\leftrightarrow$ `A cat sleeping on the sofa.`
	- dog image $\leftrightarrow$ `A dog running on the grass.`
	- airplane image $\leftrightarrow$ `An airplane flying in the sky.`

	First, pass them through the Image Encoder and Text Encoder to get the $L_2$-normalised image embedding matrix $Z_I \in \mathbb{R}^{B\times d}$ and text embedding matrix $Z_T \in \mathbb{R}^{B\times d}$. Taking pairwise dot products gives a $B\times B$ **image–text cosine similarity matrix $S$**:

	$$
	S = Z_I Z_T^\top \in \mathbb{R}^{B\times B}
	$$

	where entry $S_{ij}$ in row $i$, column $j$ is the cosine similarity between the $i$-th image and the $j$-th text. For our 3 pairs, an ideal similarity matrix $S$ might look like this (numbers purely illustrative):

	| | Cat caption | Dog caption | Airplane caption |
	|---|---:|---:|---:|
	| Cat image | **0.9** | 0.3 | 0.1 |
	| Dog image | 0.4 | **0.8** | 0.2 |
	| Airplane image | 0.1 | 0.2 | **0.9** |

	The objective is disarmingly simple: push the "true match" similarities along the main diagonal as high as they'll go, and drive the off-diagonal mismatches down. A row-wise softmax means "given an image, pick its caption"; a column-wise softmax (equivalently, row-wise on the transpose $S^\top$) means "given a caption, pick its image". Take the cross-entropy in both directions and average them:

	$$
	\mathcal{L}_{\mathrm{CLIP}}
	=
	\frac{1}{2}
	\left[
	\operatorname{CE}\left(\frac{S}{\tau},y\right)
	+
	\operatorname{CE}\left(\frac{S^\top}{\tau},y\right)
	\right]
	$$

	Here $S \in \mathbb{R}^{B\times B}$ is the cosine similarity matrix above, $\tau$ is a learnable temperature, $y=[0,1,\ldots,B-1]$ holds the indices of the true pairs along the diagonal, and $\operatorname{CE}(\cdot, y)$ is the cross-entropy loss after a row-wise softmax over the input logits.

	The most magical by-product of all this is **zero-shot classification**: once trained, you can tackle a brand-new classification task without training a classification head at all — drop the class names into a prompt like `"A photo of a {label}."`, run them through the Text Encoder, and see which description lands closest to the image vector. The shackles of the fixed class list were shattered for good.

Pan back to our main character: pause for a second, and **CLIP and DINO are really chasing the same goal by different routes** — both are trying to learn a rich, semantic global visual representation. The only difference is that CLIP has images and text vouching for each other across modalities, whereas DINO has different crops of the same image talking to one another.

## The evolution of CLIP | Pushing data, losses and training recipes to the limit

After CLIP's blockbuster debut, academia and industry kicked off a years-long "pimp my CLIP" contest. Tellingly, most follow-ups left the two-tower chassis untouched; instead, like tuning a race car, they stripped down **open data, vision-tower initialisation, data-curation recipes, contrastive losses, frozen alignment and dense-feature catch-up** one part at a time and wrung every last drop out of each.

### Open-source replication, and a dataset filtered by fighting fire with fire

OpenAI released the CLIP weights but kept its 400-million-pair training set (WIT) under lock and key. If the open-source community wanted to study CLIP's scaling laws, step one was building the data itself:

- **[[(2021 NeurIPS) LAION-400M Open Dataset of CLIP-Filtered 400 Million Image-Text Pairs|LAION-400M]]** pulled off a bit of dark comedy: **using OpenAI's own released CLIP to filter a public 400-million-pair dataset for the open-source community**. Raw web images and alt-text scraped from Common Crawl are full of irrelevant ad junk, so LAION ran a pre-trained CLIP over them to score cosine similarity, axed every pair below 0.3, and open-sourced the roughly 400 million survivors. Strictly speaking, LAION didn't invent a new algorithm — it handed the open-source multimodal world its first barrel of "free crude oil".
- **[[(2023 CVPR) Reproducible Scaling Laws for Contrastive Language-Image Learning|OpenCLIP]]** took that barrel, faithfully reproduced the two-tower architecture and contrastive loss, and systematically varied model capacity, sample count and compute to chart CLIP's scaling laws on public data. From then on, studying multimodal scaling no longer meant being at the mercy of OpenAI's private stash.

### Learn to see before you write poetry: MIM-initialised vision towers

Training a giant CLIP from random weights burns heaps of electricity and loves to diverge — asking the vision tower to learn the visual world from scratch while aligning with text at the same time is a tall order. Why not send it to self-supervised summer school first?

- **[[(2023 arXiv) EVA-CLIP Improved Training Techniques for CLIP at Scale|EVA-CLIP]]** smoothed out this "MIM first, CLIP second" relay. It starts with masked image modelling — specifically **[[(2023 CVPR) EVA Exploring the Limits of Masked Visual Representation Learning at Scale|EVA]]** (covered in detail in the next section), which predicts off-the-shelf CLIP features as its MIM target — to get an encoder that already grasps visual semantics, uses it to initialise CLIP's vision tower, and adds an engineering goodie bag of 50% random patch dropping (to save compute), the LAMB optimiser and FlashAttention. Both efficiency and stability took off.
- **[[(2024 arXiv) EVA-CLIP-18B Scaling CLIP to 18 Billion Parameters|EVA-CLIP-18B]]** pushed this formula up to an **18-billion-parameter** ceiling — the vision encoder alone accounting for a staggering **17.5B** (paired with a ~0.7B text encoder). It first laid the groundwork for the 17.5B giant by predicting the previous-generation EVA-CLIP-8B's visual features via MIM, then ran contrastive alignment for 6 billion samples seen over roughly 2 billion public image–text pairs (Merged-2B). The verdict was unmistakable: **even without closed, tens-of-billions-scale private datasets, get the initialisation and recipe right and cranking up vision capacity still works wonders.**

### Data curation is the real dark art: MetaCLIP and DFN

People soon noticed that raw volume isn't enough: unfiltered web data is wildly lopsided, with cats and dogs hogging the spotlight while rarer subjects barely register. Figuring out how to curate data became a discipline of its own:

- **[[(2024 ICLR) Demystifying CLIP Data|MetaCLIP]]** reverse-engineered the black box behind OpenAI's closely guarded WIT pipeline. The Meta FAIR team compiled a metadata vocabulary of 500,000 visual concepts from WordNet and Wikipedia, ran substring matching and counts over the raw web pool, and uncovered an eye-popping long tail: **the top 3.2% of entries swallowed a full 94.5% of all matches!** Without touching a single line of the CLIP loss, MetaCLIP beat the original OpenAI CLIP on zero-shot performance simply by capping and downsampling frequent concepts so the long tail could breathe.
- **[[(2024 ICLR) Data Filtering Networks|DFN]]** turned data selection itself into a learned model: train an image–text model on clean, high-quality data to act as a "quality inspector" (the Data Filtering Network), let it score billions of wild image–text pairs, and feed only the top scorers to the final large CLIP (yielding the well-known DFN-2B and DFN-5B datasets). The paper unearthed two counter-intuitive findings:
	- **A top student isn't necessarily a good inspector**: a filter's own zero-shot ImageNet accuracy tells you almost nothing about the quality of the dataset it curates. A model trained solely on the clean CC12M scores roughly 30% lower on ImageNet than OpenAI CLIP, yet the dataset it filters performs just as well; mix dirty data into the filter's training set, by contrast, and its filtering quality falls off a cliff even if its own ImageNet score barely budges.
	- **Fine-tuning the filter beats fine-tuning the model**: fine-tuning the final model on ImageNet tends to erode its robustness to distribution shift, whereas fine-tuning the DFN on ImageNet (alongside clean datasets like COCO and Flickr30k) and training a fresh model on the resulting filtered pool keeps that robustness intact.

### Ditching the global softmax: SigLIP's art of subtraction

Standard CLIP's global softmax loss quietly hauls around **two pieces of baggage — one obvious, one hidden**:

- **An engineering burden during training**: computing the row and column softmaxes requires an `all-gather` of features across every GPU to build the global normalising denominator. That chews through bandwidth and memory while locking everyone into a race for colossal batch sizes.
- **A semantic burden at inference**: softmax forces a relative ranking — picking the best of a bad bunch from a preset candidate list, since the probabilities have to sum to 1 — which smuggles in an assumption that classes are mutually exclusive. Yet in plenty of real applications, you don't want to assemble a line-up of competing labels at all: **you just want to ask, point-blank, whether there's a cat in this photo.** Feed CLIP a single text prompt and softmax always spits out 100%, which is useless; you're stuck inventing negative prompts or eyeballing an arbitrary cut-off on raw cosine similarity.

- **[[(2023 ICCV) Sigmoid Loss for Language Image Pre-Training|SigLIP]]** made a refreshingly clean cut: keep the two-tower architecture as is, bin the global softmax, and treat every image–text pair in the similarity matrix as an **independent binary classification problem**!

  Reusing the notation above, let $S = Z_I Z_T^\top \in \mathbb{R}^{B\times B}$ be the $L_2$-normalised image–text cosine similarity matrix (with entry $S_{ij}$ giving the cosine similarity between the $i$-th image and $j$-th text), and define the pair labels:

  $$
  y_{ij} =
  \begin{cases}
  +1, & i = j \\
  -1, & i \ne j
  \end{cases}
  $$

  SigLIP's pairwise sigmoid loss is then:

  $$
  \mathcal{L}_{\mathrm{SigLIP}}
  =
  -\frac{1}{B}
  \sum_{i=1}^{B}
  \sum_{j=1}^{B}
  \log \sigma
  \Big(
  y_{ij}(t S_{ij} + b)
  \Big)
  $$

  Here $\sigma(\cdot)$ is the sigmoid function, $t$ is a learnable temperature scale (parameterised as $\exp(t')$ to keep it positive), and $b$ is a learnable bias. There's a crucial bit of deep-learning alchemy tucked away here: because the $B\times B$ matrix holds $B$ positives against $B^2 - B$ negatives, the paper deliberately **initialises $b$ to a large negative value (such as $-10$)** so the model defaults to predicting "no match" at the start, keeping the flood of negatives from blowing the gradients sky-high on step one.

  Dropping global normalisation kills three birds with one stone:
  - **Less painful training**: below a batch size of 16k it comfortably trounces softmax CLIP, so a handful of GPUs is enough for a solid run; at the top end, it dodges the cross-GPU sync nightmare of a giant matrix, letting batch sizes scale towards a million.
  - **Freer inference**: with its learned scale $t$ and bias $b$ baked in, you can take a single image and a single query and compute $\sigma(t S_{ij} + b)$ for a standalone match probability — no mutually exclusive label list required, making it a natural fit for presence queries ("is X in this picture?") and multi-label settings (though given the lopsided positive–negative prior during training, you'll still want to calibrate the threshold for your use case in practice).

### Locking the vision tower: LiT bolts a "language plug-in" onto pure vision models

- **[[(2022 CVPR) LiT Zero-Shot Transfer with Locked-image Text Tuning|LiT]]** (Locked-image Tuning, from the same Google crew behind SigLIP) asked a pointed question: if you already have a ridiculously strong pre-trained vision encoder, why tear it down and retrain it just to align with text?

  LiT's winning recipe is blunt and effective — **LU (Locked-image, Unlocked-text)**: freeze the pre-trained vision tower solid and train only a Text Encoder, forcing the text embeddings to adapt to the existing visual feature space. This became the go-to playbook for hooking pure-vision self-supervised foundation models up to language: **push the representation as far as it will go with pure vision first, then bolt on a "text interface" at the end with image–text data** — spoiler: DINOv3's text alignment later on is an upgraded take on this exact formula.

```ad-rem
title: 🧩 Bonus Easter egg: if the image tower is frozen, why not freeze the text tower too?
collapse: closed

Seeing LiT freeze the image tower and train only the text tower, most people have the same first instinct: **pre-trained vision and language models are both so strong now — why train a text tower from scratch at all? Why not freeze both and slap a lightweight adapter on top of each to align them?**

In fairness, the LiT authors in 2022 didn't miss the idea — they were just hemmed in by the era. Locking the image tower wasn't just because it was "hard to train"; the bigger worry was that noisy web alt-text would wreck hard-won visual features. Meanwhile, the go-to text encoders of the time (like BERT) didn't produce sentence embeddings whose geometry lined up neatly with visual space, so freezing both sides and forcing them together through a shallow projection lost to unlocking the text tower and training it from scratch.

By 2024–2025, however, the tables had turned. Once unimodal vision models (like DINOv2/v3) and modern sentence encoders (like [[(2023 arXiv) Towards General Text Embeddings with Multi-stage Contrastive Learning|GTE]], [[(2025 ICLR) NV-Embed Improved Techniques for Training LLMs as Generalist Embedding Models|NV-Embed-v2]] and All-RoBERTa) each grew strong enough, their feature spaces converged on remarkably similar geometry (with more than a whiff of the **Platonic Representation Hypothesis** about it) — often separated by little more than a lightweight mapping. Better still is the cheat-code engineering payoff: **freeze both backbones and you can pre-compute features for tens of millions of image–text pairs offline and cache them to disk; when it's time to train the two adapters, neither giant model has to sit in GPU memory, so a single card can push batch sizes into the tens of thousands and finish in hours.**

Standout works from the last couple of years running with this "freeze both + dual adapters" idea include:

- **[[(2025 CVPR) Assessing and Learning Alignment of Unimodal Vision and Language Models|SAIL]] (CVPR 2025 Highlight)**: freezes both DINOv2 and a pre-trained language model (such as GTE or NV-Embed-v2), adds a single lightweight GLU alignment layer on each side, and trains on cached offline features. With only about **6%** of the paired image–text data and **roughly 5 hours on a single A100** (batch size cranked to **32,768**), it hit **73.4%** ImageNet zero-shot accuracy — edging past CLIP-L trained on LAION-400M (72.7%). Along the way, it surfaced a neat insight: an SSL vision model's cross-modal alignment potential tracks its **k-NN clustering quality** far more closely than its linear-probing score.
- **[[(2025 CVPR) Harnessing Frozen Unimodal Encoders for Flexible Multimodal Alignment|Freeze-Align]] (CVPR 2025)**: starts by using linear CKA to pair up unimodal encoders whose semantic spaces already get along (like DINOv2 + All-RoBERTa-Large), then sticks a lightweight projection head on each side — reaching **76.3%** ImageNet zero-shot accuracy with **1/20 of the paired data and 1/65 of the compute**, while inheriting DINOv2's fine-grained localisation and the language model's long-text chops for free.
- *(A minimalist bonus round)* There's even **[[(2023 NeurIPS) ASIF Coupled Data Turns Unimodal Models to Multimodal without Training|ASIF]] (NeurIPS 2023)**, which refuses to train a single neuron — pick a set of image–text pairs as a "Rosetta Stone", and purely by measuring how new inputs relate to those anchors, two black-box unimodal models can talk across the divide.

**Back to our main character: which route did Meta's own [[(2025 CVPR) DINOv2 Meets Text A Unified Framework for Image- and Pixel-Level Vision-Language Alignment|dino.txt]] and DINOv3 pick?**

Interestingly, Meta skipped "freeze everything to save compute" and went for a **"hybrid compromise"** sitting halfway between LiT and dual-side adapters:
- **Image side (frozen backbone + light adapter)**: keep the DINOv2/v3 backbone frozen, stack **2 trainable Transformer blocks** on top as a vision adapter, and concatenate `[CLS]` with pooled patch features for alignment — preserving local spatial detail so the model can also tackle open-vocabulary pixel segmentation.
- **Text side (still unlocked and trained from scratch)**: following the LiT playbook — unlock the entire text encoder and train it from scratch.

In short, it's all about your compute budget: **if you're a single-GPU researcher looking to cheaply bolt a language plug-in onto a strong unimodal model, go "freeze both + dual adapters"; if you're a big lab with GPUs to spare trying to max out the alignment ceiling and pixel-level dense tasks, take the `dino.txt` / DINOv3 route of "frozen vision + light vision adapter + fully unlocked text tower".**
```

### Patching CLIP's "dense feature" blind spot: SigLIP 2 and Perception Encoder

By 2025, there was no dodging the CLIP family's biggest Achilles' heel: **features trained with global image–text alignment tear through captioning and zero-shot classification, only to fall flat the moment you ask for local dense tasks like segmentation or depth estimation.** Confronted with the same chronic flaw, Google and Meta turned in two radically different — and equally clever — answers:

- **[[(2025 arXiv) SigLIP 2 Multilingual Vision-Language Encoders with Improved Semantic Understanding, Localization, and Dense Features|SigLIP 2]]** took the "why not have it all?" route. Keeping the original SigLIP architecture (for drop-in weight compatibility) and upgrading to a multilingual vocabulary, it drafted in two waves of reinforcements at once:
  - **A bolt-on localisation-and-captioning decoder (LocCa)**: hooked up to the unpooled patch features, it jointly trains whole-image captioning, referring-expression localisation and region captioning, forcing the patch tokens to cough up spatial locations and OCR detail.
  - **Calling pure visual SSL back off the bench late in training (SILC & TIPS)**: once training hits **80% completion**, it switches on two extra objectives lifted almost verbatim from DINO and iBOT — **Local-to-Global self-distillation** (the student sees local crops and chases an EMA teacher viewing the full image) and **Masked Prediction** (randomly mask 50% of the student's patches and predict the teacher's corresponding patch features). Neater still, augmented views go solely to the SSL losses while the untouched image stays with the image–text loss — pocketing dense features without disturbing image–text alignment.

- **[[(2025 NeurIPS) Perception Encoder The Best Visual Embeddings Are Not at the Output of the Network|Perception Encoder (PE)]]** was Meta FAIR's left-field counterpoint, giving the game away right in its subtitle — *"the best visual features aren't in the last layer at all!"*

  The authors first took **5.4 billion** MetaCLIP-filtered public image–text pairs and burned through **86 billion samples** at an eye-watering global batch size of **131,072**, producing a powerhouse base model, `PEcore`. Then, poking through its internal layers, they stumbled on a surprise: the contrastive loss had skewed the final layer heavily towards global semantics, while the real **spatial detail and multimodal gold were hiding in the middle layers**! Since the model had already learned it all and simply wasn't surfacing it at the output, why not post-train specialised variants to pull that middle-layer richness up to the top:
  - **`PEcore`**: the original workhorse, built for image–text alignment, zero-shot classification and retrieval.
  - **`PElang`**: aligned for language models, so its visual output plugs cleanly into large language models.
  - **`PEspatial`**: uses its own **middle layers** (say, layer 41 of PE-G) as a semantic teacher alongside **SAM 2.1's mask logits** as a spatial-geometry teacher, pulling dense features back to the final layer from both sides.

Looking back, those two flagship 2025 vision–language models feel almost like an unwitting tee-up for DINOv3: even heavyweights like SigLIP 2 and PE couldn't rescue their dense features without either sneaking DINO/iBOT-style visual self-supervision back in for the final 20% of training, or patching the last layer with intermediate layers and SAM 2.1. Which leads naturally to the next twist in the story: if two-tower global alignment always leaves something on the table, what happens if you fold vision and language into a single **multimodal token-level prediction framework**?

## Multimodal pre-training | From global "matchmaking" to savouring every token

CLIP plays matchmaker between images and text with the dot product of two global vectors, yet that "lump-it-all-together" alignment is awfully coarse. Take `A black cat sitting on a red sofa.`: so long as the global vectors for the whole image and the whole sentence land close enough, CLIP's loss drops cleanly — as for **which patches are the black cat and which are the red sofa**, CLIP never explicitly bothers to keep track.

To push visual representations to finer granularity — and force images and text into close-quarters combat at the token level — researchers began throwing contrastive learning, captioning, masked modelling and autoregressive prediction into the same multimodal melting pot.

- **[[(2022 TMLR) CoCa Contrastive Captioners are Image-Text Foundation Models|CoCa]]** (Contrastive Captioners) refuses to pick a side — **contrastive learning or captioning? Both, please.**

  The architecture is strikingly elegant: an image encoder on one side, and a text decoder **split in two** on the other. The first half stays text-only (no cross-attention), feeding its output into a CLIP-style contrastive loss against the image; the second half switches cross-attention on to peek at the image features and dutifully predicts the next text token autoregressively, word by word, for the captioning loss:

  $$
  \mathcal{L}_{\mathrm{CoCa}}
  =
  \lambda_{\mathrm{con}}\mathcal{L}_{\mathrm{con}}
  +
  \lambda_{\mathrm{cap}}\mathcal{L}_{\mathrm{cap}}
  $$

  To let one visual backbone capture the big picture without sacrificing fine detail, CoCa caps the vision tower with two **attentional poolers**: the contrastive branch is compressed into 1 global vector, while the generative branch keeps 256 fine-grained visual tokens for the decoder. One model, and it sweeps zero-shot classification, image–text retrieval and captioning in one fell swoop.

- **[[(2022 ICLR) BEiT BERT Pre-Training of Image Transformers|BEiT]]** is an old friend we already unpacked in the previous post on self-supervised learning: use a pre-trained visual tokeniser to compress continuous images into discrete visual token IDs, mask some patches and put the ViT through a "visual cloze test". It gets a cameo here for one move with far-reaching consequences — **flat-out disguising images as discrete token sequences, just like text** — which cleared the runway for the unified multimodal pre-training objectives that followed.

- **[[(2023 CVPR) Image as a Foreign Language BEiT Pretraining for Vision and Vision-Language Tasks|BEiT-3]]** announces its ambition right in the title: *study images as a foreign language (Imglish)!*

  To cram text-only, image-only and paired image–text data into a single unified 1.9B-parameter model, it rolled out the **Multiway Transformer**: every modality shares the same self-attention (handling cross-modal interaction), while the FFNs fork into modality-specific expert paths — each layer has its own vision FFN and language FFN, and the top 3 layers add a dedicated image–text fusion FFN. It also upgraded to the semantics-aware BEiT v2 visual tokeniser. More radically still, every training objective boils down to one **Masked Data Modeling** recipe:
  - **Text only**: mask some text tokens and fill in the missing words.
  - **Image only**: mask some image patches and predict their discrete visual token IDs.
  - **Image–text pairs**: stitch image and text together and mask them jointly — say, looking at a cat photo to fill in `A [MASK] sleeping on the sofa.` — forcing the model to crib answers across modalities via the shared attention and welding fine-grained correspondences straight into its parameters.

- **[[(2023 CVPR) EVA Exploring the Limits of Masked Visual Representation Learning at Scale|EVA]]** voted no on BEiT's "discrete visual vocabulary": training a discrete tokeniser is a hassle and bleeds semantics — **a pre-trained CLIP image encoder is already sitting right there, so why wouldn't you just have MIM regress CLIP's continuous visual features instead?**

  The recipe is dead simple: run the full image through a frozen OpenAI CLIP-L/14 to extract each patch's semantic features as the "answer key", then feed a version with 40% masked out in random blocks into a plain **1.0B-parameter** ViT, training it to chase the masked CLIP features with a negative cosine similarity loss. Remarkably, this step uses only around 29.6 million public unlabelled images (zero captions required), yet bags both CLIP's high-level semantics and MIM's local geometric structure in one shot. It also pays off the foreshadowing from the previous section — **train EVA on CLIP features, initialise a stronger EVA-CLIP from EVA, then use EVA-CLIP-8B as the teacher to snowball into an 18B behemoth** — easily the smoothest feat of lifting yourself by your own bootstraps in multimodal AI.

- **[[(2023 arXiv) ONE-PEACE Exploring One General Representation Model Toward Unlimited Modalities|ONE-PEACE]]** cranks the ambition all the way up to a grand unification of three modalities — vision + language + audio (4B parameters). Its architecture takes a page from BEiT-3, pairing modality-specific adapters and FFNs with shared cross-modal self-attention, while training is driven by two general-purpose, modality-agnostic contrastive tasks:
  - **Cross-Modal Aligning Contrast**: pull paired image–text and audio–text global representations together to align the entire semantic space.
  - **Intra-Modal Denoising Contrast**: randomly mask some units within a single modality (image patches or text tokens) and have the model predict the masked features from the visible context, using a contrastive loss to pull them towards the true target features from the full input and push them away from other distractor tokens — just the cure for weak fine-grained representations.

  The show-stopper is how it extends to new modalities: train on image–text pairs from LAION-2B first; then, in stage two, train on audio–text pairs with the shared self-attention and text parameters frozen, updating only the audio branch — and **without ever seeing a single image–audio pair, the model still managed to use text as a bridge, unlocking remarkably strong emergent cross-modal image–audio retrieval.**

- **[[(2025 CVPR) Multimodal Autoregressive Pre-training of Large Vision Encoders|AIMv2]]** (from Apple, with former FAIR member Alaaeldin El-Nouby — from the earlier gossip — on the author list) goes all in on the single paradigm large language models love best: **unified autoregressive prediction (next-token prediction)**.

  It always puts an image's $N$ patches up front and appends the caption's $M$ text tokens right behind them in a single multimodal sequence: the vision encoder extracts image features and hands them to a multimodal decoder with causal attention, which walks down the sequence and **first regresses the upcoming image patches' pixels with MSE, then predicts the following text tokens one by one with cross-entropy**. Tucked inside is a neat architectural trick — during pre-training the vision encoder uses **prefix attention** (tokens in a randomly chosen image prefix attend bidirectionally, while the rest stay causal), guaranteeing zero answer leakage during pre-training while letting you treat the entire image as the prefix at inference to switch back to fully bidirectional feature extraction for free. Ultimately, the 3B encoder hits **89.5%** on ImageNet-1K with its backbone frozen, and the paper's experiments show that adding autoregressive image-pixel prediction on top of captioning doesn't just lift scores across the board — it is also less prone to saturating as data scales up.

Here's a quick cheat sheet lining up the "training playbooks" of the vision and multimodal foundation models above — the differences jump out at a glance:

| Model | Image-side training objective | Text-side training objective |
| --- | --- | --- |
| [[(2021 ICML) Learning Transferable Visual Models From Natural Language Supervision\|CLIP]] | Global image–text contrastive learning | Global image–text contrastive learning |
| [[(2022 TMLR) CoCa Contrastive Captioners are Image-Text Foundation Models\|CoCa]] | Global image–text contrast + fine-grained visual conditioning (via poolers) | Unimodal image–text contrast + multimodal autoregressive captioning |
| [[(2022 ICLR) BEiT BERT Pre-Training of Image Transformers\|BEiT]] | Masked Visual Token Classification | None |
| [[(2023 CVPR) Image as a Foreign Language BEiT Pretraining for Vision and Vision-Language Tasks\|BEiT-3]] | Masked Visual Token Classification | Masked Language Modeling |
| [[(2023 CVPR) EVA Exploring the Limits of Masked Visual Representation Learning at Scale\|EVA]] | Masked regression of continuous CLIP features | No direct text objective (inherits CLIP semantics indirectly) |
| [[(2023 arXiv) ONE-PEACE Exploring One General Representation Model Toward Unlimited Modalities\|ONE-PEACE]] | Cross-modal aligning contrast + intra-modal denoising contrast | Cross-modal aligning contrast + intra-modal denoising contrast (also extended to audio) |
| [[(2025 CVPR) Multimodal Autoregressive Pre-training of Large Vision Encoders\|AIMv2]] | Autoregressive pixel regression (MSE) | Autoregressive text token prediction (CE) |

## Large-scale visual self-supervision | Ditching the text crutch: how far can images go alone?

CLIP and its entire extended family of modded cousins all lean heavily on captions. Step outside the comfort zone of natural web photos — into **medical imaging, satellite remote sensing, cell microscopy or astronomy** — and good captions instantly become a luxury. Who on earth is writing captions for tens of millions of pathology slides and satellite tiles?

So we're right back at square one: **throw away both text and human labels, let images learn solely from themselves — can that produce a vision foundation model that goes toe-to-toe with CLIP, or even beats it?**

### Leaving the ImageNet greenhouse: testing the waters on a hundred million wild images

Early self-supervised learning had been playing it safe inside ImageNet's "manicured greenhouse" (centred subjects, balanced classes, neat framing). To move towards real foundation models, step one was tossing those algorithms out into the messy wilds of the internet to see if they could weather the storm:

- **[[(2016 CACM) YFCC100M The New Data in Multimedia Research|YFCC100M]]** gave the community its first proper "wild proving ground": roughly 100 million public Flickr media records (overwhelmingly images, with a smattering of video and metadata). For pure visual SSL, you can ignore the text and tags altogether and throw these hundred million casually framed, heavily long-tailed photos at an algorithm to see whether it holds up.
- **[[(2019 ICCV) Scaling and Benchmarking Self-Supervised Visual Representation Learning|Scaling SSL]]** put YFCC100M to work as a thorough "stress test", running early self-supervised pretext tasks like Jigsaw and Colorization across varying dataset sizes and CNN capacities. Its takeaway was sobering: **putting up big numbers on ImageNet proves little; digesting messy wild distributions and scaling smoothly with data and compute is the real ticket to a foundation model.**
- **[[(2019 ICCV) Unsupervised Pre-Training of Image Features on Non-Curated Data|DeeperCluster]]** (the familiar FAIR Paris line-up again: Mathilde Caron, Piotr Bojanowski, Julien Mairal and Armand Joulin) hauled their DeepCluster method into nearly a hundred million wild YFCC100M images. At that scale of uncurated data, flat K-means is both too expensive and prone to collapsing into lopsided clusters, so they switched to **hierarchical clustering** (coarse groups first, then finer splits inside each) and bolted on **RotNet rotation prediction**, a strong trick at the time. The model predicts both how far an image was rotated and which cluster it belongs to, periodically recomputing cluster pseudo-labels as its features improve.

### The SEER family: swallowing a billion wild images whole in the CNN era

With that trial run under its belt, Meta FAIR put its foot to the floor to see what would happen with **zero data filtering, a billion wild images and a ten-billion-parameter CNN**:

- **[[(2021 arXiv) Self-supervised Pretraining of Visual Features in the Wild|SEER]]** (SElf-supERvised) grabbed roughly **1 billion** random, unfiltered Instagram images and trained a large RegNetY of up to **1.3 billion parameters** using **SwAV**'s online clustering (multi-view augmentation, learnable prototypes and Sinkhorn–Knopp balanced assignment). No predefined classes, no captions, no cherry-picking — it proved flat out that discriminative SSL can take a billion-image firehose of wild data and come out standing.
- **[[(2022 arXiv) Vision Models Are More Robust And Fair When Pretrained On Uncurated Images Without Supervision|SEERv2]]** pushed this CNN giant up to an astonishing **10 billion parameters** (RegNetY-10B). Looking past standard classification benchmarks, it focused on distribution-shift robustness, geographic diversity, fairness and fine-grained retrieval — and made a compelling case that once a model isn't locked into ImageNet's Western-skewed, everyday-object label set, its representations turn out noticeably less biased and fairer in the real world.

### You can't just dump data in: Divide and Contrast's "specialist classes"

SEER showed that swallowing wild images whole could work, yet pushback came quickly: **is dumping an unfiltered hotchpotch into the pot really worth it?**

Think about how contrastive learning behaves: toss a cat, a sports car, a skyscraper and a burger into the same batch, and the model can tell them apart with a quick squint at colours and silhouettes — zero incentive to learn finer detail. Pack a batch with **different breeds of cat**, though, and it suddenly has to pay attention to ear shape, coat colour and facial structure.

- **[[(2021 ICCV) Divide and Contrast Self-Supervised Learning From Uncurated Data|DnC]]** (Divide and Contrast) turned that "split into specialist classes, tailor the teaching" intuition into a clean pipeline: train a base model on the full wild pool to extract features, use K-means to partition the images into semantically coherent "specialist classes" (an all-animals track, an all-buildings track, and so on), train a dedicated self-supervised expert on each cluster to sharpen fine-grained discrimination, and finally distil both the base model's broad knowledge and each expert's specialist chops back into one unified model.

  DnC marked a pivotal turning point: **in pure visual SSL, how you organise and filter your data (data curation) matters just as much as piling up raw volume.**

### DINOv2: careful "data curation" + training global and local together

If SEER was the CNN era's swan song for swallowing wild images whole, **[[(2024 TMLR) DINOv2 Learning Robust Visual Features without Supervision|DINOv2]]** was the turning point that fused "data curation + ViT scaling + joint self-supervision" into an instant classic.

First came a major overhaul of the data recipe. Instead of gulping down wild web images blind, DINOv2 ran a pre-trained vision encoder over more than a billion internet photos, deduplicated them aggressively, and used curated datasets like ImageNet and Google Landmarks as "seed anchors" for similarity retrieval (supplemented by some cluster sampling), sifting out a high-purity diet of roughly **142 million images** — **LVD-142M**. (Bit of foreshadowing: retrieval anchored to seed datasets delivers high quality, yet it also creates a bottleneck when you want to scale indefinitely — which is why DINOv3 eventually switched to fully automatic hierarchical cluster sampling to curate 1.689 billion images.)

On the objective side, DINOv2 unveiled the "golden trio" that carried over to DINOv3:
  - **DINO Loss**: image-level global self-distillation, aligning the Student across views with the EMA Teacher's global prototype distribution.
  - **iBOT Loss**: patch-level masked latent reconstruction, having the Student chase the Teacher's local prototype distribution at masked positions.
  - **KoLeo Loss**: a uniformity regulariser that pushes sample features apart across the embedding space so they don't clump together and collapse.

Backed by a 1.1B-parameter ViT-g teacher distilled down into a family of smaller students, DINOv2 didn't just hold its own on classification and retrieval — it opened up a huge gap on dense tasks like **semantic segmentation, monocular depth estimation and local feature matching**. For the first time, the field had to reckon with a new reality: **without a single line of text, a pure visual self-supervised model can go head-to-head with — and even beat — public CLIP models across a wide sweep of vision tasks.**

### Web-DINO: can pure visual SSL actually scale to 7B?

Even after DINOv2's strong showing, one nagging question lingered in the multimodal crowd: *pure visual SSL keeps trailing CLIP on multimodal understanding tasks like VQA — is that because it lacks language supervision, or simply because DINOv2 is too small and trained on too little data?*

- **[[(2025 ICCV) Scaling Language-Free Visual Representation Learning|Web-SSL / Web-DINO]]** staged a genuinely fair head-to-head. Pulling from the same web pool as **MetaCLIP**, the authors stripped out every caption, kept only the images, and scaled pure visual self-supervision — both **Web-DINO** (the DINOv2 route) and **Web-MAE** (masked reconstruction) — up to **7B parameters**. The verdict shattered the myth: **match model capacity and data scale, and pure visual SSL can tie or even beat CLIP across a suite of VQA and classic vision benchmarks!**

  Then came the plot twist. As the thorough check-up later in the DINOv3 paper reveals, Web-DINO 7B shines on global tasks, yet put its **dense features** to the test and the cracks show, with clear weaknesses in local representation quality. That nailed down DINOv3's central pain point: **blindly scaling DINOv2 up to 7B won't save dense features from degrading over long training runs.**

### Franca: open data + Russian-doll clustering + stripping out positional bias

Also targeting large-scale pure visual SSL, **[[(2026 CVPR) Franca Nested Matryoshka Clustering for Scalable Visual Representation Learning|Franca]]** took a refreshingly open-source-friendly route (trained on ImageNet-21K and a subset of ReLAION-2B, with its data recipe, training code and weights all open-sourced), and tackled three subtle pain points in clustering-based SSL in one sweep:

- **Nested Matryoshka Clustering**: cluster a stack of car photos and you might group them by make, by model, or by colour. Traditional methods hand you a single fixed-size prototype space, forcing coarse and fine granularities to elbow each other for room. Franca instead takes the encoder's $d$-dimensional output feature vector:

  $$
  z = [z_1, z_2, \ldots, z_d]
  $$

  and, like a set of Russian dolls, slices out prefix subspaces of different lengths:

  $$
  z_{1:d/4}, \qquad z_{1:d/2}, \qquad z_{1:d}
  $$

  feeding each into its own projection head and a clustering head with a different prototype count — short prefixes handle coarse categories while the full vector digs into fine-grained distinctions, each doing its job without stepping on the others' toes.
- **CyclicMask**: randomly applies cyclic shifts to the visible region during masked image modelling, breaking the statistical bias where image borders and centres end up systematically masked or systematically visible.
- **RASA (Removal of Absolute Spatial Attributes)**: linearly strips out the "absolute spatial coordinate information" entangled in patch features during post-training — so a patch's representation reflects "what object is here", rather than staying glued to "whether it sits in the top-left or bottom-right of the frame".

---

## Wrap-up | DINOv3 at the crossroads of three routes

Stepping back from this sweeping history of vision foundation models, the past decade-plus of relentless competition boils down to **three intersecting main tracks**:

1. **Fully supervised pre-training**: running from AlexNet, VGG and ResNet up to ViT and the 22-billion-parameter ViT-22B, it proved the brute-force power of "big architecture + big data" beyond doubt — yet it could never escape human annotation costs or the ceiling of a closed vocabulary.
2. **Weakly supervised and multimodal pre-training**: from early bags of words and hashtags to CLIP, SigLIP, CoCa, BEiT-3, AIMv2 and Perception Encoder, it used natural language to smash the fixed class list — yet it stalls in "caption-free" domains like scientific imaging, and global image–text alignment naturally plays favourites, short-changing local dense features.
3. **Large-scale pure visual self-supervision**: evolving from DeeperCluster and SEER through to DINOv2, Web-DINO and Franca, it proved that image pixels alone contain an inexhaustible supply of supervision — no human labellers, and no waiting around for captions.

| Learning paradigm | Source of supervision | Core strengths and typical bottlenecks | Representative models |
|---|---|---|---|
| **Supervised Learning** | Human/semi-automatic class labels | Most direct signal; limited by annotation cost and closed vocabularies | AlexNet, ResNet, ViT, ViT-22B |
| **Weakly-Supervised / Multimodal** | Associated text such as captions and hashtags | Open vocabulary, strong global semantics; depends on captions, and local dense features tend to lag behind | CLIP, ALIGN, SigLIP 2, PE, AIMv2 |
| **Self-Supervised Learning** | Cross-view contrast, clustering, masked reconstruction, etc. | Zero metadata required, works across domains; very large models are prone to dense feature degradation over long training runs | SEER, DINOv2, Web-DINO, Franca |

**DINOv3 plants its flag right at the frontier of that third route.** Its ambition couldn't be clearer: no labels, no captions — just a clever automatic data-curation pipeline, a 7B-class architecture and pure visual self-supervised objectives, still producing a general-purpose vision foundation model that leaves the field behind.

Yet just like the trap Web-DINO stumbled into, and the chronic issue Franca tried to patch with RASA, scaling ViTs up and training them longer brought a nasty gremlin to the surface: **global semantics keep climbing, while local dense features quietly turn blurry and messy — even getting scrambled by bizarre high-norm artefacts and absolute positional bias.**

How do you untangle that knot inside a ViT so a 7-billion-parameter giant still spits out razor-sharp dense feature maps after a gruelling million training steps? That brings us to the final chapter of DINOv3's Related Work, and the ultimate prelude to Gram anchoring: **Dense Transformer Features**.
