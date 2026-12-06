---
title: "手撕 DINOv3（三）：视觉基础模型相关文献"
description: "梳理 DINOv3 论文引用的视觉基础模型相关文献。"
date: 2026-12-06
updated: 2026-12-06
series: "手撕 DINOv3"
series_order: 3
tags:
  - ai/deep-learning
  - ai/computer-vision
  - ai/self-supervised-learning/DINOv3
slug: "dinov3-03"
publish: true
source: "随笔/手撕 DINOv3/手撕 DINOv3 ：03 – 视觉基础模型相关文献.md"
---

回头看视觉基础模型（Vision Foundation Models）的发家史，你会发现它压根不是一上来就奔着自监督学习去的。相反，早期的故事更像是一场美丽的“副产品奇迹”：大家原本只是想在有标注的大数据集上卷图像分类刷榜，结果无意间发现——**顺手练出来的内部特征，居然能直接拿去干检测、分割等各种毫不相干的视觉活儿。**

从此，CV 圈的野心彻底变了：不再满足于给每个任务手搓一个专用模型，而是开始琢磨怎么炼出一套“万金油”式的通用视觉表征。沿着这条主线，整个领域一路狂飙，先后把**网络架构、数据规模、弱监督图文对齐、多模态预训练和纯视觉自监督**挨个卷了个遍。

## 监督预训练｜打着分类的幌子，觉醒了“通用表征”

深层视觉特征能当通用基座用，故事得从 2012 年那场把传统手工特征（SIFT、HOG 们）按在地上摩擦的大爆发说起：

- **[[(2012 NeurIPS) ImageNet Classification with Deep Convolutional Neural Networks|AlexNet]]** 一脚踹开了深度学习革命的大门。表面上，它只是用深度卷积神经网络在 ImageNet 1000 分类上打出了断层式领先；但更深远的意义在于，为了把这 1000 类彻底分清，网络被迫在端到端训练中自发长出了一套从底层边缘纹理、中层局部部件到高层物体语义的层次化特征——传统 CV 工程师手调十几年的特征工程，一夜之间成了历史文物。
- **[[(2009 CVPR) ImageNet A Large-Scale Hierarchical Image Database|ImageNet]]** 与 **[[(2015 IJCV) ImageNet Large Scale Visual Recognition Challenge|ILSVRC]]** 则是这场革命背后真正的“幕后推手”。前者借助 WordNet 的语义树搭起了海量图像的分类骨架，后者则把大家耳熟能详的 **ImageNet-1K**（约 128 万张训练图、1000 类）打造成了全行业公认的“统一高考考场”。没有这套大规模、标准化的数据与评测体系，后面的架构内卷压根无从谈起。
- **[[(2014 CVPR) Learning and Transferring Mid-Level Image Representations using Convolutional Neural Networks|CNN Transfer Learning]]** 正式捅破了“分类模型 → 视觉基模”的这层窗户纸。作者发现，把在 ImageNet 上训好的 AlexNet 卷积层参数**直接冻住**，只把学到的中层表征搬过来，在顶上接几层轻量适配层，就能在 PASCAL VOC 等目标分类和定位任务上大杀四方。这篇论文奠定了整个视觉基础模型最底层的信条：**预训练时干的活儿，和下游真正用它干的活儿，完全可以不是一回事。**

```ad-rem
title: 🍉 彩蛋：Maxime Oquab
collapse: closed
顺手瞅一眼这篇 2014 年 CVPR 的一作名字——**Maxime Oquab**。没错，正是十一年后 DINOv2 和 DINOv3 的共同一作兼通讯作者！兜兜转转十几年，巴黎这帮人从“冻住 AlexNet 迁移”一路干到“冻住 7B DINOv3 通吃全场”，这波在自家论文里引自己十一年前的旧作，堪称学术界最强回旋镖。
```

既然“预训练分类器 = 通用特征提取器”这条路走通了，全社区紧接着就陷入了极其纯粹的**骨干网络架构军备竞赛**——怎么把 CNN 做得更深、表达能力更强？

- **[[(2015 ICLR) Very Deep Convolutional Networks for Large-Scale Image Recognition|VGG]]** 把“大力堆小核”的简洁美学玩到了极致。与其笨重地用大卷积核，不如把步长为 1 的 $3\times 3$ 小卷积一路叠上去：连叠两个 $3\times 3$ 就能凑出和单个 $5\times 5$ 相同的理论感受野，在输入输出与中间通道数均为 $C$ 时，卷积权重数却能从 $25C^2$ 省到 $18C^2$（不计偏置），还顺手在中间多白嫖了一层非线性激活函数。更少的参数、更强的表达力，直接把网络深度推到了十几层。
- **[[(2015 CVPR) Going Deeper with Convolutions|GoogLeNet]]** 则走了另一条“横向拓宽”的精明路线：既然不知道当前视野里物体到底有多大，那就在同一个 Inception Module 里**并行塞进不同尺寸的卷积核和池化分支**，最后沿通道拼一块儿——小核抠细节，大核看全局，全都要。为了防止并行分支把算力炸穿，它还极有先见之明地大量塞入 $1\times 1$ 卷积做通道降维（bottleneck），把参数和 FLOPs 死死按在了地板上。
- **[[(2016 CVPR) Deep Residual Learning for Image Recognition|ResNet]]** 则一举终结了“网络越深越难训”的噩梦。当时大家撞上了一个极反直觉的**退化问题（degradation problem）**：就算靠 BatchNorm 稳住了梯度，单纯把网络叠得更深，连*训练集上的误差*都会不降反升——说明堆叠的非线性层连最简单的“恒等映射（啥也不干直接透传）”都很难学好。ResNet 的解法优雅到让人拍大腿：不让网络直接硬拟合目标映射 $H(x)$，而是改学残差 $F(x)=H(x)-x$，再通过跳跃连接（skip connection）输出：
  $$y = x + F(x)$$

  如果某一层暂时派不上用场，优化器只要把 $F(x)$ 往零压就行，原始信息顺着捷径畅通无阻。这一笔不仅直接解锁了上百层深度的 CNN，更作为“残差连接（Residual Connection）”成了后来整个 Transformer 时代雷打不动的标配零件。

## Scaling｜家里有矿的大力出奇迹，与没矿硬抠的逆袭

当 ResNet 们把网络深度和表达能力卷到一定程度后，一个很现实的问题砸在了所有人脸上：**训练集还是 ImageNet 那一百多万张图，继续把模型往大里堆，真不会过拟合到妈都不认识吗？**

答案是：得数据、模型两手抓，一起往上干。于是 CV 圈正式迈入 Scaling 时代——而且好戏在于，这一时期隐约上演了一场精彩的“双线暗战”：一边是手里握着私有超级金矿 **JFT** 的 Google 一路大力出奇迹，另一边则是没有 JFT 的团队（尤其是 Meta FAIR）绞尽脑汁靠半监督和神仙配方硬刚。

### CNN 的终极扩张：海量噪标与伪标签

- **[[(2017 ICCV) Revisiting Unreasonable Effectiveness of Data in Deep Learning Era|JFT-300M]]** 是 Google 第一次大方亮出家底：自家内部攒了约 3 亿张带噪声多标签的图像（涵盖上万个类别）。研究者拿不同体量的数据集预训练 CNN，再迁移到分类、检测和分割任务上，得出了一个既振奋又烧钱的结论——**即使标签远不如 ImageNet 精细、满屏都是自动生成的噪声，下游性能依然随着数据规模呈对数级稳步上涨。** 暴力堆数据，真香。
- **[[(2020 ECCV) Big Transfer (BiT) General Visual Representation Learning|BiT]]** 把这条“纯监督 + 大力出奇迹”的路线在 CNN 上推向了巅峰。它拿 [[(2016 ECCV) Identity Mappings in Deep Residual Networks|ResNet-v2]]（一路放大到 ResNet-152x4）横跨 ImageNet-1K、ImageNet-21K 和 JFT-300M 三个量级狂训，并顺手解决了一个极其关键的工程坑：BatchNorm 在超大规模分布式训练和跨领域迁移时极容易掉链子，BiT 果断将其全换成 **Group Normalization + Weight Standardization**，再配上一套简洁的下游微调规则。它没发明任何花里胡哨的新任务，只是冷酷地证明了一件事：**只要数据和模型够大，平平无奇的监督预训练就能炼出顶级通用表征。**

当然，并不是每家实验室兜里都揣着三亿张带标图片。没矿怎么办？Meta FAIR（二作依然是老熟人 **Hervé Jégou**）决定用“魔法打败魔法”——让已有的分类器自己给野生图片打标：

- **[[(2019 arXiv) Billion-scale semi-supervised learning for image classification|Billion-scale Semi-Supervised Learning]]** 玩了一手漂亮的 Teacher–Student 半监督杠杆。先在 ImageNet 上训好一个 Teacher，拿它去扫荡约十亿张无标注的互联网图片；接着按类别挑出预测置信度最高的 Top-$K$ 张图（既保质量又防类别严重失衡），带着这些伪标签去从头训更大的 Student，最后再回 ImageNet 有标数据上微调收口。比如 Teacher 觉得某张野生图八成是 `cat`，这张图就能被拉进 Student 的题库。这套玩法成功把十亿级无标数据变成了监督信号，但天花板也很明显——**学生能认识什么概念，永远逃不出 Teacher 原本那个封闭词表的五指山。**

### Transformer 跨界接管：从“吃数据怪兽”到 220 亿参数

随着数据体量跨进亿级门槛，CV 圈终于按捺不住，开始把隔壁 NLP 如日中天的 Transformer 搬了过来。

- **[[(2021 ICLR) An Image is Worth 16x16 Words Transformers for Image Recognition at Scale|ViT]]** 干了件极简却足以改写视觉史的事：把图像像切豆腐一样劈成固定大小的 patches（比如 $224\times 224$ 按 $16\times 16$ 切成 196 块），线性投影成 token 序列，加上位置编码和 `[CLS]` token，直接原汁原味塞进标准 Transformer Encoder 里做分类。和 CNN 不同，ViT 压根没有内置“局部感受野”和“平移等变性”这类**视觉归纳偏置（inductive bias）**，全靠 Self-Attention 硬学 patch 间的全局关系。这也导致初代 ViT 极其“挑食”：只在 ImageNet-1K 上训会被 ResNet 按着打，唯有靠 JFT-300M 这种海量数据喂饱了，才能反杀 CNN、一飞冲天。

眼看 Google 又靠着 JFT 把 ViT 玩出了花，没矿的同行们不服了——正如 DINOv3 原文里暗戳戳吐槽的那样，“手里没有 JFT，想把原版 ViT 训到同样水平可费了老大劲了”。扛起这面反攻大旗的，又是 FAIR 巴黎（Touvron、Massa、Jégou 等老班底）：

- **[[(2021 ICML) Training data-efficient image transformers & distillation through attention|DeiT]]** 证明了 ViT 压根不需要 JFT 也能在纯 ImageNet-1K 上起飞。一方面靠把数据增强、正则化和优化策略拉满；另一方面祭出了极有巧思的 **Distillation Token**——在 `[CLS]` 和 patch tokens 之外，专门多塞一个可学习的 `[DIST]` token，让 `[CLS]` 老老实实学真实标签，让 `[DIST]` 去学一位现成 CNN 老师（如 [[(2020 CVPR) Designing Network Design Spaces|RegNetY]]）的预测结果。更有意思的是，作者发现直接取老师 argmax 类别的**硬标签蒸馏**效果比软蒸馏还好——本质上是花钱给缺心眼的 ViT 请了个 CNN 家教，把局部归纳偏置手把手教了进去。
- **[[(2022 ECCV) DeiT III Revenge of the ViT|DeiT III]]** 更是直接叫板“ViT 的复仇”：干脆把 CNN 老师和蒸馏 token 全撤了，改用二元交叉熵（BCE）损失、化繁为简的 3-Augment 增强和 LayerScale，在更适合 Transformer 脾气的训练配方下把性能又推高一截。这一仗彻底说明：早期 ViT 在中小数据集上拉垮，锅不只在“数据不够多”，更在于大家还在拿训 CNN 的老黄历硬套 Transformer。

而另一边，架构天花板彻底打开后，Google 的重工业 Scaling 机器继续全速轰鸣：

- **[[(2022 CVPR) Scaling Vision Transformers|Scaling ViT]]** 系统摸清了模型参数、数据量与算力之间的 Scaling Laws，把数据集一路扩到了 **JFT-3B**（30 亿图），顺手炼出了约 18 亿～20 亿参数的巨兽 **ViT-G**（骨干约 1.84B），还配套改出了省显存的 Adafactor 优化器和多头注意力池化（MAP）头。路线彻底清晰了：与其给每个任务绞尽脑汁手搓花哨结构，不如死磕一个通用 Transformer 往大了扩。
- **[[(2023 ICML) Scaling Vision Transformers to 22 Billion Parameters|ViT-22B]]** 则把纯监督视觉模型推向了令人窒息的 **220 亿参数**高度（搭配 **JFT-4B** 喂养）。参数一上百亿，标准 Transformer 的注意力 logits 随时准备原地爆炸导致训练崩盘；作者祭出 **Query-Key Normalization（QK-Norm）** 摁住发散，又借来并行化 Transformer Block 提升硬件吞吐，硬生生证明了视觉 Transformer 同样吃得下百亿参数红利。

走到这里，视觉基础模型的“第一条大道”已经铺到了尽头：更大的 Transformer + 更大的有标注数据集 = 更强的通用表征。

但一个极其现实的死胡同也横在了眼前：**如果预训练永远绕不开人为定义类别体系和人工（或半自动）打标，那这条路终究会被标注成本和封闭词表锁死上限。** 想要真正放飞数据规模，就得换一种不用人工打标的监督来源——于是，大家齐刷刷把目光投向了互联网上随处可见的免费“配文”。

## 弱监督学习｜让自然语言当免费打工仔

既然请人类苦哈哈地给图片打标太烧钱，那干脆看看互联网上现成的“免费标注”——每天都有无数网友一边发图，一边顺手配上文字描述、评论和 Hashtags。这些野生文本虽然粗糙、跑题还满屏噪声，但好歹免费管够，而且天然带着语义信息。

**弱监督学习（Weakly-Supervised Learning, WSL）** 的算盘打得很精：既然现成的图文数据满大街都是，何必自己重新建标注工厂？

### 从“词袋”到“短语”：早期文字当标签的试水

有意思的是，早期把“野生文字”玩出花的，清一色还是 **FAIR** 自家班底（Armand Joulin 和 Laurens van der Maaten 领衔）：

- **[[(2016 ECCV) Learning Visual Features from Large Weakly Supervised Data|Bag-of-Words Visual Pretraining]]** 先拿 YFCC100M 里的约 1 亿张 Flickr 图片及配文试了水。假设一张图配文是 `A black cat sleeps on the sofa.`，它直接把句子拆成 `black`、`cat`、`sleeps`、`sofa` 这一袋散装单词，让 CNN 当成多目标分类硬猜。语法？词序？统统不管。虽然配文经常丢三落四甚至图文不符，但只要数据量够大，模型照样能从图像与单词的统计共现里捞出相当靠谱的视觉特征。
- **[[(2017 ICCV) Learning Visual N-Grams from Web Data|Visual N-Grams]]** 很快发现“词袋”有个硬伤：图里要是同时有只黑猫和条白狗，光猜出 `black`、`white`、`cat`、`dog` 四个散词，鬼知道谁是黑的谁是白的。于是它把预测目标升级成了 `black cat`、`white dog` 这种保留局部词序的短语，并借用语言模型里的 n-gram 平滑机制兜底低频甚至未见过的词组。更重要的是，这篇工作早在 2017 年就演示了**基于自然语言短语的零样本迁移（zero-shot transfer）**——堪称几年后 CLIP 零样本神话的精神老祖宗（后来 OpenAI 发 CLIP 论文时，还专门把它请出来当历史基准对比）。

### Hashtag 狂潮：几十亿张 Instagram 贴图的暴力美学

既然 Flickr 一亿张图都这么好使，坐拥 Instagram 这座超级矿山的 Facebook（Meta）显然坐不住了：

- **[[(2018 ECCV) Exploring the Limits of Weakly Supervised Pretraining|Hashtag Supervision]]** 直接把数据规模干到了令人发指的 **35 亿张 Instagram 图片**（IG-3.5B-17k），拿网友随手打的 `#cat`、`#pet`、`#cute` 当监督信号狂训 [[(2017 CVPR) Aggregated Residual Transformations for Deep Neural Networks|ResNeXt]]。面对野生标签极度严重的 Zipfian 长尾分布，作者祭出三板斧：通过 WordNet 归并同义标签、用重采样拉高长尾概念的曝光率，以及一个极其好用的损失技巧——如果一张图有 $k$ 个有效标签，就把目标分布设为这 $k$ 类各占 $1/k$（其余为 0），直接用 Softmax Cross-Entropy 去拟合（效果远胜常规的多标签二元交叉熵）。
- **[[(2022 CVPR) Revisiting Weakly Supervised Pre-Training of Visual Perception Models|SWAG]]**（Supervised Weakly through hashtAGs）则是四年后的“现代化复刻升级版”。它沿用了这套均匀目标交叉熵和长尾重采样配方，把盘子进一步扩到约 **36 亿张图、27k–28k 个规范 Hashtags**，并将骨干网络全面换装成 **RegNetY 和 ViT**。事实证明，哪怕到了 Transformer 时代，几十亿张 Instagram 贴图喂出来的视觉迁移能力依然强得离谱。

不过，无论是预测词袋、短语还是 Hashtag，这一整套玩法的骨子里还是把文字塞进了一个**封闭的固定分类表**里。文字并没有真正拥有自己的上下文语义表达能力——直到双塔对比学习掀了桌子。

### 图文对比学习：ALIGN 与 CLIP 的双塔封神

既然图像能编码，文本也能编码，干嘛非要让视觉模型去死记硬背几万个固定词条？**同时训一个 Image Encoder 和一个 Text Encoder，让它们在同一个特征空间里“隔空认亲”不香吗？**

- **[[(2021 ICML) Scaling Up Visual and Vision-Language Representation Learning With Noisy Text Supervision|ALIGN]]** 是 Google 一贯的“大力出奇迹”风格：懒得费劲精筛数据，直接从网页里捞了约 **18 亿对**满是噪声的原始 alt-text 图文对，配对 **[[(2019 ICML) EfficientNet Rethinking Model Scaling for Convolutional Neural Networks|EfficientNet]] + BERT** 跑双塔对比学习——同对图文拉近，错配图文推远。它给出了一个极其硬核的结论：**只要数据体量足够大，规模本身就能把文本噪声按在地上摩擦。**
- **[[(2021 ICML) Learning Transferable Visual Models From Natural Language Supervision|CLIP]]** 则彻底引爆了整个多模态时代。OpenAI 攒了 4 亿对经过筛选的图文数据（WIT），把早年费力不讨好的“看图逐字生成文本”换成更宽松的“batch 内图文配对”——实测这一换，**零样本迁移的训练效率直接暴涨 4 到 10 倍**。
	具体怎么算？假设一个 batch 里有 $B=3$ 组图文对：
	- 猫图 $\leftrightarrow$ `A cat sleeping on the sofa.`
	- 狗图 $\leftrightarrow$ `A dog running on the grass.`
	- 飞机图 $\leftrightarrow$ `An airplane flying in the sky.`

	先用 Image Encoder 和 Text Encoder 分别提取 $L_2$ 归一化后的图像嵌入矩阵 $Z_I \in \mathbb{R}^{B\times d}$ 和文本嵌入矩阵 $Z_T \in \mathbb{R}^{B\times d}$，然后两两做点积，就能得到一个 $B\times B$ 的**图文余弦相似度矩阵 $S$**：

	$$
	S = Z_I Z_T^\top \in \mathbb{R}^{B\times B}
	$$

	其中第 $i$ 行第 $j$ 列的元素 $S_{ij}$ 表示第 $i$ 张图片与第 $j$ 段文本的余弦相似度。以上面 3 组图文对为例，理想的相似度矩阵 $S$ 大概长这样（数值仅为示意）：

	| | 猫的描述 | 狗的描述 | 飞机的描述 |
	|---|---:|---:|---:|
	| 猫的图片 | **0.9** | 0.3 | 0.1 |
	| 狗的图片 | 0.4 | **0.8** | 0.2 |
	| 飞机的图片 | 0.1 | 0.2 | **0.9** |

	训练目标直白得近乎优雅——把主对角线上的“正主”相似度往死里推高，把非对角线的“错配”往死里压低。按行做 Softmax 是“看图挑文”，按列做 Softmax（等价于对转置矩阵 $S^\top$ 按行做 Softmax）是“看文挑图”，两边各算一次交叉熵取平均：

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

	其中，$S \in \mathbb{R}^{B\times B}$ 为上述图文余弦相似度矩阵，$\tau$ 为可学习的温度系数，$y=[0,1,\ldots,B-1]$ 为主对角线上正确图文配对的索引，$\operatorname{CE}(\cdot, y)$ 表示对输入 logits 按行做 Softmax 后计算的交叉熵损失。

	这一招最魔幻的副产品就是 **Zero-shot Classification**：训完之后，哪怕面对一个从未训练过的新分类任务，你也完全不用再训分类头——直接把类别名塞进类似 `"A photo of a {label}."` 的文本模板里过一遍 Text Encoder，再看图片向量离哪句描述最近就行。固定分类表的紧箍咒，至此被彻底砸碎。

把镜头拉回我们的主角：仔细想想，**CLIP 和 DINO 其实在干一件殊途同归的事**——两者都在拼命学一套强语义的全局视觉表征。区别只在于，CLIP 靠的是“图与文”的跨模态互证，而 DINO 靠的是“同一张图不同裁剪视图”的自我对话。

## CLIP 的演进｜数据、损失与训练策略的全面内卷

CLIP 一战封神后，学术界和工业界立马开启了长达数年的“魔改 CLIP 大赛”。有意思的是，大部分后续工作压根没动双塔架构的根基，而是像改装赛车一样，把**开源数据、视觉塔初始化、数据清洗配方、对比损失函数、冻结对齐和密集特征补课**挨个拆开卷了个底朝天。

### 开源复刻与“用魔法打败魔法”的数据池

OpenAI 当年只放出了 CLIP 权重，却把 4 亿图文训练集（WIT）捂得死死的。开源社区想研究 CLIP 的 Scaling Laws，第一步只能自己造数据：

- **[[(2021 NeurIPS) LAION-400M Open Dataset of CLIP-Filtered 400 Million Image-Text Pairs|LAION-400M]]** 干了件颇具黑色幽默的事——**拿 OpenAI 放出来的 CLIP，去给开源社区筛一套 4 亿规模的公开图文数据集**。直接从 Common Crawl 抓网页图片和 alt-text，里面混杂着大量图文无关的广告烂词；LAION 干脆拿预训练好的 CLIP 算一遍图文余弦相似度，把低于 0.3 的垃圾配对一刀切掉，剩下的约 4 亿对全部开源。严格来说，LAION 贡献的不是新算法，而是给整个开源多模态界送来了第一桶“免费原油”。
- **[[(2023 CVPR) Reproducible Scaling Laws for Contrastive Language-Image Learning|OpenCLIP]]** 接过这桶原油，把双塔架构和对比损失原汁原味复现了一遍，并系统控制模型容量、样本量和算力，在公开数据上把 CLIP 的 Scaling Laws 摸了个透。从此研究多模态 Scaling，终于不用再看 OpenAI 的私有数据脸色了。

### 先练内功再对诗：MIM 初始化视觉塔

从随机初始化硬训超大规模 CLIP，既费电又容易训崩——视觉塔一边要从零认世界，一边还要和文本塔搞对齐，实在有点为难它。不如让视觉塔先去自监督班里补补课？

- **[[(2023 arXiv) EVA-CLIP Improved Training Techniques for CLIP at Scale|EVA-CLIP]]** 把这套“先 MIM、后 CLIP”的接力赛跑顺了：先用掩码图像建模（即下一节要细讲的 **[[(2023 CVPR) EVA Exploring the Limits of Masked Visual Representation Learning at Scale|EVA]]**，拿现成 CLIP 特征当 MIM 预测目标）训出一个已经懂视觉语义的编码器，拿来直接初始化 CLIP 的视觉塔，再叠加随机丢弃 50% 图像 patch（省算力）、LAMB 优化器和 FlashAttention 等工程大礼包，训练效率和稳定性双双起飞。
- **[[(2024 arXiv) EVA-CLIP-18B Scaling CLIP to 18 Billion Parameters|EVA-CLIP-18B]]** 直接把这条路线怼到了 **180 亿参数**的天花板——其中光视觉编码器就占了惊人的 **17.5B**（配一个约 0.7B 的文本编码器）。它先拿上一代 EVA-CLIP-8B 的视觉特征当 MIM 监督目标把 17.5B 巨兽的底子打牢，再在约 20 亿公开图文对（Merged-2B）上累计刷了 60 亿样本做对比对齐。结果很硬核：**就算不靠闭源的百亿级私房数据，只要初始化和配方到位，猛拉视觉模型容量照样能出奇迹。**

### 数据清洗才是真玄学：MetaCLIP 与 DFN

大家很快意识到，光靠堆数量不够，互联网原始数据里充满了“猫狗霸屏、冷门物种查无此人”的严重偏科。怎么筛数据，本身成了一门大学问：

- **[[(2024 ICLR) Demystifying CLIP Data|MetaCLIP]]** 直接把 OpenAI 藏着掖着的 WIT 数据清洗黑盒给“逆向拆解”了。Meta FAIR 团队从 WordNet 和维基百科攒了一张包含 50 万个视觉概念的元数据词表，拿着词表去原始图文池里做子串匹配和计数，结果发现了一个吓人的长尾现象——**排名前 3.2% 的热门词条，竟然吃掉了全库 94.5% 的匹配次数！** MetaCLIP 一行没改 CLIP 损失，光靠给高频概念强行设上限下采样、保住长尾概念的多样性，就把零样本性能干翻了原版 OpenAI CLIP。
- **[[(2024 ICLR) Data Filtering Networks|DFN]]** 则把“挑数据”本身做成了一个可学习的模型：先拿干净的高质量数据训一个图文模型当“质检员”（Data Filtering Network），让它去给几十亿野生图文对打分，只留高分样本去喂最终的大号 CLIP（由此筛出了大名鼎鼎的 DFN-2B 和 DFN-5B）。这篇论文挖出了两个极其反直觉的洞察：
	- **高分“好学生”未必是好“质检员”**：过滤器自身在 ImageNet 上的零样本精度，和它筛出的数据集质量几乎不相关——比如只用干净数据 CC12M 训出的模型，自身 ImageNet 精度比 OpenAI CLIP 低了约 30%，筛出的数据集却同样能打；反之，一旦给过滤器的训练集掺进脏数据，哪怕它自己的 ImageNet 精度掉得不多，筛选能力也会瞬间断崖式崩塌。
	- **微调过滤器比直接微调模型更稳**：直接拿最终模型去 ImageNet 上微调容易损失分布偏移鲁棒性，但先拿 ImageNet（搭配 COCO、Flickr30k 等高质数据）去微调 DFN 再让它筛数据，用筛出的数据集训出来的新模型反倒能稳稳保住鲁棒性。

### 砸碎全局 Softmax：SigLIP 的优雅减法

标准 CLIP 用的全局 Softmax 损失，其实藏着**一明一暗两重包袱**：

- **训练时的工程包袱**：算行、列 Softmax 时，必须把所有显卡上的特征 `all-gather` 到一起凑齐全局归一化分母。这不仅吃通信和显存，还逼着大家拼命卷超大 batch size。
- **应用时的语义包袱**：Softmax 本质上是在一组预设候选词里“矮子里拔将军”（概率之和强行归一为 1），隐含着类别互斥的假设。但在很多真实场景里，我们压根不想提前凑齐一堆竞争类别——**我就想单刀直入地问一句：这张图里到底有没有猫？** 对 CLIP 来说，只给一个文本提示词做 Softmax 永远输出 100%，毫无意义，你只能硬编负类提示词或者自己拍脑袋定原始余弦相似度的截断阈值。

- **[[(2023 ICCV) Sigmoid Loss for Language Image Pre-Training|SigLIP]]** 端出了一记极其干脆的减法：保留双塔架构不变，把全局 Softmax 直接扔进垃圾桶，改把相似度矩阵里的每一个图文配对都当成**独立的二分类问题**！

  沿用上一节的记号，令 $S = Z_I Z_T^\top \in \mathbb{R}^{B\times B}$ 为 $L_2$ 归一化后的图文余弦相似度矩阵（元素 $S_{ij}$ 表示第 $i$ 张图与第 $j$ 段文本的余弦相似度），定义配对标签：

  $$
  y_{ij} =
  \begin{cases}
  +1, & i = j \\
  -1, & i \ne j
  \end{cases}
  $$

  SigLIP 的逐对 Sigmoid 损失写作：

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

  其中，$\sigma(\cdot)$ 为 Sigmoid 函数，$t$ 为可学习的温度缩放系数（实际参数化为 $\exp(t')$ 保证为正），$b$ 为可学习的偏置项。注意这里藏着一个非常关键的炼丹细节：因为 $B\times B$ 矩阵里有 $B$ 个正样本却有 $B^2 - B$ 个负样本，论文专门把 $b$ **初始化为一个大负数（如 $-10$）**，让模型开局默认全判“不匹配”，防止海量负样本在第一步就把梯度炸飞。

  去掉全局归一化后，可谓一箭三雕：
  - **训练更省心**：在 batch size 小于 16k 时效果显著吊打 Softmax CLIP，几张卡就能炼出好模型；往大了扩，又能省掉跨卡同步整张大矩阵的通信噩梦，把 batch size 推向百万级。
  - **推理更自由**：得益于自带学好的缩放 $t$ 和偏置 $b$，拿到单张图和单个查询词，直接算 $\sigma(t S_{ij} + b)$ 就能输出独立的匹配概率——无需提前准备互斥的竞争词表，天然适配“图里有没有某物”以及多标签判别场景（当然，受训练期极度悬殊的正负样本先验影响，具体落地时仍可根据业务微调一下概率阈值）。

### 锁死视觉塔：LiT 给纯视觉模型装上“语言外挂”

- **[[(2022 CVPR) LiT Zero-Shot Transfer with Locked-image Text Tuning|LiT]]**（Locked-image Tuning，和 SigLIP 出自 Google 同一拨班底）问了一个直击灵魂的问题：如果手里已经有了一个强到离谱的预训练视觉编码器，做图文对齐时干嘛非要把它拆了重训？

  LiT 给出的最佳配方简单粗暴——**LU（Locked-image, Unlocked-text）**：直接把预训练好的视觉塔冻得死死的，只训一个 Text Encoder，逼着文本向量乖乖去迁就现成的视觉特征空间。这条路线直接成了后来纯视觉自监督基模对接语言世界的标准答案：**先用纯视觉把表征练到极致，最后再拿图文数据给它装个“文本接口”**——剧透一下，DINOv3 后面搞的文本对齐（Text Alignment），玩的正是这套路子的升级版。

```ad-rem
title: 🧩 延伸彩蛋：图像塔都冻住了，干脆把文本塔也冻住行不行？
collapse: closed

看到 LiT 锁死图像塔、只训文本塔，很多人的第一反应都是：**既然预训练视觉模型和语言模型现在都这么强了，干嘛还从头训文本塔？两头全冻死，顶上各挂一个轻量 Adapter 对齐不香吗？**

其实 2022 年的 LiT 当年并非没想到，而是被时代卡了脖子：一方面，锁图像塔不只因为“难训”，更怕拿满屏噪声的网页 alt-text 把好不容易练成的视觉表征给“训废了”；另一方面，当年常用的纯文本模型（如 BERT）句子级表征和视觉空间几何对齐度还不够高，两头全冻只靠浅层投影硬掰，效果打不过直接放开文本塔从头训。

但到了 2024–2025 年，风向彻底反转了。当单模态视觉模型（如 DINOv2/v3）和现代句子嵌入模型（如 [[(2023 arXiv) Towards General Text Embeddings with Multi-stage Contrastive Learning|GTE]]、[[(2025 ICLR) NV-Embed Improved Techniques for Training LLMs as Generalist Embedding Models|NV-Embed-v2]]、All-RoBERTa）各自卷到足够强时，它们的特征空间在几何结构上已经高度趋同（颇有点**柏拉图表征假说**的味道）——中间往往只隔着一层极轻的映射变换。更爽的是工程上的“作弊级”红利：**两座主塔全冻住，就能提前把几千万图文对离线抽完特征存盘；真正训两个 Adapter 时显存里压根不用塞大模型，单张卡就能拉出几万的超大 Batch Size，几小时直接收工。**

近两年把这套“双冻 + 双端 Adapter”玩出花的代表作包括：

- **[[(2025 CVPR) Assessing and Learning Alignment of Unimodal Vision and Language Models|SAIL]]（CVPR 2025 Highlight）**：同时冻住 DINOv2 和预训练语言模型（如 GTE / NV-Embed-v2），仅在两头各挂一个轻量 GLU 对齐层、加载离线特征训练。结果只用了约 **6%** 的图文配对数据、**单张 A100 跑约 5 小时**（Batch Size 拉到 **32,768**），ImageNet 零样本精度就干到了 **73.4%**，直接反超 LAION-400M 训出来的 CLIP-L（72.7%）。顺手还挖出一个极有意思的规律：SSL 视觉模型的跨模态对齐潜力，跟它的 **k-NN 聚类质量**强相关，反而没那么看重 linear probing 分数。
- **[[(2025 CVPR) Harnessing Frozen Unimodal Encoders for Flexible Multimodal Alignment|Freeze-Align]]（CVPR 2025）**：先拿线性 CKA 挑出语义空间最投缘的单模态搭档（如 DINOv2 + All-RoBERTa-Large），再在两头各接轻量投影头，用 **1/20 的配对数据和 1/65 的算力**把 ImageNet 零样本精度推到 **76.3%**，顺带白嫖了 DINOv2 的局部定位和语言模型的长文本能力。
- *（极简主义番外）* 甚至还有连一个神经元都懒得训的 **[[(2023 NeurIPS) ASIF Coupled Data Turns Unimodal Models to Multimodal without Training|ASIF]]（NeurIPS 2023）**——挑一批图文对当“罗塞塔石碑”，纯靠新样本与锚点的相对相似度，就能让两个黑盒单模态模型隔空对话。

**回到主角：Meta 自家的 [[(2025 CVPR) DINOv2 Meets Text A Unified Framework for Image- and Pixel-Level Vision-Language Alignment|dino.txt]] 和 DINOv3 选了哪条路？**

有意思的是，Meta 并没有选“全冻省算力”，而是走了一条夹在 LiT 和双端 Adapter 中间的 **“改良混血路线”**：
- **图像侧（冻主干 + 挂轻 Adapter）**：冻住 DINOv2/v3 骨干，在顶上额外挂 **2 层可训练的 Transformer Block** 当视觉 Adapter，并把 `[CLS]` 和池化后的 patch 特征拼在一起对齐——专门为了保住局部空间细节，让模型顺手能打开放词汇像素分割。
- **文本侧（依然全放开从头训）**：延续 LiT 思路，把整个文本编码器放开从头训。

说白了，选型背后全是预算哲学：**单卡科研党想低成本给强单模态模型接上语言外挂，冲“双冻 + 双端 Adapter”；大厂算力管够、想把对齐上限和像素级密集任务抠到极致，就走 `dino.txt` / DINOv3 这套“冻视觉 + 轻视觉 Adapter + 全放开文本塔”。**
```

### 给 CLIP 补上“密集特征”短板：SigLIP 2 与 Perception Encoder

一路卷到 2025 年，大家终于直面了 CLIP 家族最大的阿喀琉斯之踵：**全局图文对齐训出来的特征，看图说话和零样本分类猛如虎，一干分割、深度估计这类局部密集任务就露怯。** 面对同一个顽疾，Google 和 Meta 各自交出了一份截然不同、却同样精彩的答卷：

- **[[(2025 arXiv) SigLIP 2 Multilingual Vision-Language Encoders with Improved Semantic Understanding, Localization, and Dense Features|SigLIP 2]]** 走的是“博采众长、全都要”的路线。在保留原版 SigLIP 架构（方便无缝替换权重）和升级多语言词表的基础上，一口气塞进了两波外援：
  - **外挂定位描述解码器（LocCa）**：接在未池化的 patch 特征后面，同时练整图描述、指代表达定位和区域描述，硬逼着 patch 特征把空间位置和 OCR 细节吐出来。
  - **训练后期请回纯视觉 SSL（SILC & TIPS）**：当训练跑到 **80% 进度**后，额外开启两个跟 DINO 和 iBOT 几乎如出一辙的目标——**Local-to-Global 自蒸馏**（学生看局部裁剪去追看全图的 EMA 老师）和 **Masked Prediction**（随机遮住学生 50% 的 patch，去预测老师的对应 patch 特征）。更讲究的是，增强视图只喂给 SSL，原图留给图文损失，既白嫖了密集特征，又不破坏图文对齐。

- **[[(2025 NeurIPS) Perception Encoder The Best Visual Embeddings Are Not at the Output of the Network|Perception Encoder (PE)]]** 则是 Meta FAIR 交出的另一份脑洞大开的答卷，副标题直接把底牌亮在了脸上——*“最好的视觉特征，根本不在网络的最后一层！”*

  作者先用 MetaCLIP 筛出来的 **54 亿**公开图文对，以 **131,072** 的恐怖全局 batch size 狂刷 **860 亿样本**，炼出了超强基座 `PEcore`。随后一扒拉内部各层特征，发现了一个惊人的事实：图文对比损失把最后一层训得过于偏向全局语义，可模型真正的**空间细节和多模态宝藏，其实全藏在中间层里**！既然模型早就学会了、只是没在最后一层吐出来，那干脆分门别类做后训练，把中间层的内功“抽”到输出层来：
  - **`PEcore`**：原版主力，专攻图文对齐、零样本分类与检索。
  - **`PElang`**：做语言模型对齐，让视觉输出顺滑对接大语言模型。
  - **`PEspatial`**：一边拿自家**中间层**（如 PE-G 第 41 层）当语义老师，一边请来 **SAM 2.1 的 mask logits** 当空间几何老师，双管齐下把密集特征拉回最后一层。

回头看这两篇 2025 年的顶级图文模型，简直像极了对 DINOv3 的隔空铺垫：哪怕强如 SigLIP 2 和 PE，为了救回密集特征，一个不得不在最后 20% 偷偷请回 DINO/iBOT 式的纯视觉自监督，另一个不得不拿中间层和 SAM 2.1 给最后一层打补丁。这也顺理成章地引出了下一段故事：既然纯双塔全局对齐总觉得差点火候，那干脆直接把图文融合塞进同一个**多模态 Token 级预测框架**里会怎么样？

## 多模态预训练｜从全局“认亲”到 Token 级细嚼慢咽

CLIP 靠两个全局向量的点积把图和文牵上了红线，但这种“一揽子打包对齐”实在有点粗线条。拿 `A black cat sitting on a red sofa.` 来说，只要整张图和整句话的全局向量凑得够近，CLIP 的损失就能降得很漂亮——至于画面里**哪几块 patch 是黑猫、哪几块 patch 是红沙发**，CLIP 压根没显式管过。

为了把视觉表征逼得更细腻、让图像和文本在 Token 级别贴身肉搏，研究者开始把对比学习、看图写话（Captioning）、掩码建模和自回归预测统统拉进同一个多模态熔炉里。

- **[[(2022 TMLR) CoCa Contrastive Captioners are Image-Text Foundation Models|CoCa]]**（Contrastive Captioners）干脆不做选择题——**对比学习和看图写话，我全都要。**

  它的结构设计极其优雅：一边是图像编码器，另一边是**一分为二**的文本解码器。文本解码器的前半段只看纯文本（不接交叉注意力），吐出的表征拿去跟图像算 CLIP 风格的对比损失；后半段则打开 Cross-Attention 偷看图像特征，老老实实逐词自回归预测下一个 Text Token，算 Captioning 损失：

  $$
  \mathcal{L}_{\mathrm{CoCa}}
  =
  \lambda_{\mathrm{con}}\mathcal{L}_{\mathrm{con}}
  +
  \lambda_{\mathrm{cap}}\mathcal{L}_{\mathrm{cap}}
  $$

  为了让同一个视觉骨干既懂全局又不丢细节，CoCa 还在视觉塔顶上巧妙地挂了两个**注意力池化层（Attentional Poolers）**：对比分支压成 1 个全局向量，生成分支保留 256 个细粒度视觉 token 喂给解码器。一套模型下来，零样本分类、图文检索、看图写话一把梭哈。

- **[[(2022 ICLR) BEiT BERT Pre-Training of Image Transformers|BEiT]]** 这位老熟人在上一篇《自监督学习》里咱们已经盘过：先用预训练好的 Visual Tokenizer 把连续图像压成离散的 Visual Token IDs，再遮住部分 patch 让 ViT 做“看图完形填空”。这里把它再拎出来客串一下，是因为它干了一件影响深远的事——**强行把图像伪装成了跟文字一样的离散 Token 序列**，直接为后面统一多模态预训练目标铺平了跑道。

- **[[(2023 CVPR) Image as a Foreign Language BEiT Pretraining for Vision and Vision-Language Tasks|BEiT-3]]** 直接把野心写在了标题里：*把图像当成一门外语（Imglish）来学！*

  为了把纯文本、纯图像和图文对塞进同一个 1.9B 参数的统一大模型里，它端出了 **Multiway Transformer**：所有模态共享同一个 Self-Attention（负责跨模态交互），但 FFN 按模态各走各的专家通道——每层都有独立的视觉 FFN 和语言 FFN，最顶上 3 层再额外配上专门管图文融合的 FFN。Visual Tokenizer 也升级成了带语义的 BEiT v2 分词器。训练目标更是极端统一，统统归结为一套 **Masked Data Modeling**：
  - **纯文本**：遮住部分 Text Tokens，完形填空猜原词。
  - **纯图像**：遮住部分 Image Patches，猜离散的 Visual Token IDs。
  - **图文对**：把图和文拼一块儿联合遮蔽——比如看着猫图填 `A [MASK] sleeping on the sofa.`，逼着模型顺着共享注意力跨模态抄答案，把细粒度对应关系焊死在参数里。

- **[[(2023 CVPR) EVA Exploring the Limits of Masked Visual Representation Learning at Scale|EVA]]** 则对 BEiT 的“离散视觉词表”投了一票反对：费劲训一套离散 Tokenizer 既麻烦又容易丢语义，**手里不是现成摆着预训练好的 CLIP 图像编码器吗？直接让 MIM 去回归 CLIP 的连续视觉特征不香吗！**

  具体做法极其直给：把完整图片喂给冻结的 OpenAI CLIP-L/14 抽出每个 patch 的语义特征当“标准答案”，再把随机块状遮蔽了 40% 的图片喂给一个 **1.0B 参数**的纯 ViT，用负余弦相似度硬追被遮住位置的 CLIP 特征。神奇的是，这一步只用到了约 2960 万张公开无标图片（压根不需要配文），却把 CLIP 的高层语义和 MIM 的局部几何结构一锅端了。而这也正好接上了上一节留的伏笔——**用 CLIP 特征训出 EVA，拿 EVA 初始化训出更强的 EVA-CLIP，再拿 EVA-CLIP-8B 当老师滚出 18B 巨兽**，堪称多模态界最丝滑的“左脚踩右脚”自举神功。

- **[[(2023 arXiv) ONE-PEACE Exploring One General Representation Model Toward Unlimited Modalities|ONE-PEACE]]** 把格局直接拉到了“视觉 + 语言 + 音频”三模态大一统（4B 参数）。架构思路和 BEiT-3 异曲同工，采用各模态专属的 Adapter 与 FFN，配上一套跨模态共享的 Self-Attention，训练则靠两大与具体模态无关的通用对比任务驱动：
  - **Cross-Modal Aligning Contrast（跨模态对齐对比）**：把成对的图文、音文全局表征拉近，把整个语义空间对齐。
  - **Intra-Modal Denoising Contrast（模态内去噪对比）**：在单一模态内部随机遮蔽部分单元（图像 patch 或文本 token），让模型根据可见上下文预测被遮蔽位置的特征，并在对比损失里把它推向完整输入对应的真实目标特征、推离其他干扰 token，专治细粒度表征不足。

  最秀的是它的扩展方式：先在 LAION-2B 上训好图文，第二阶段训音文对时直接冻住共享自注意力和文本参数、只更音频分支——结果**全程没见过一对“图像 - 音频”配对数据，模型愣是靠文本搭桥，涌现出了极强的跨模态图音检索能力。**

- **[[(2025 CVPR) Multimodal Autoregressive Pre-training of Large Vision Encoders|AIMv2]]**（Apple 出品，前面八卦里提过的原 FAIR 成员 Alaaeldin El-Nouby 就在作者栏里）干脆彻底拥抱大语言模型最爱的单一范式：**统一自回归预测（Next-Token Prediction）**。

  它把一张图的 $N$ 个 patch 永远排在前面、对应描述的 $M$ 个 text token 拼在后面，组成一条完整的多模态序列：视觉编码器先提图像特征，再交由一个采用因果注意力（Causal Attention）的多模态解码器，顺着序列**先用 MSE 回归后续图像 patch 的像素，再接着用 Cross-Entropy 逐词预测后续文本 token**。这里藏着一个极聪明的架构巧思——视觉编码器在预训练时采用 **Prefix Attention**（随机挑一段图像前缀允许内部双向互看，其余维持因果），既保证预训练绝不泄题，又让推理时能把整张图直接设为前缀、零成本切回纯双向特征提取。最终 3B 编码器冻住骨干就在 ImageNet-1K 上刷出 **89.5%**，而且论文实测证明：比起单纯的看图写话（Captioning），加上图像像素自回归预测不仅全面提分，随数据扩容时也更不容易触顶饱和。

拉张速查表，把上面这一溜视觉与多模态基模的“修炼心法”摆在一起，差异一目了然：

| 模型                                                                                                         | 图像侧训练目标                             | 文本侧训练目标                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------ | ----------------------------------------------- |
| [[(2021 ICML) Learning Transferable Visual Models From Natural Language Supervision\|CLIP]]                  | 全局图文对比学习                           | 全局图文对比学习                                |
| [[(2022 TMLR) CoCa Contrastive Captioners are Image-Text Foundation Models\|CoCa]]                           | 全局图文对比 + 细粒度视觉条件（经 Pooler） | 单模态图文对比 + 多模态自回归 Captioning        |
| [[(2022 ICLR) BEiT BERT Pre-Training of Image Transformers\|BEiT]]                                           | Masked Visual Token Classification         | 无                                              |
| [[(2023 CVPR) Image as a Foreign Language BEiT Pretraining for Vision and Vision-Language Tasks\|BEiT-3]]    | Masked Visual Token Classification         | Masked Language Modeling                        |
| [[(2023 CVPR) EVA Exploring the Limits of Masked Visual Representation Learning at Scale\|EVA]]              | Masked CLIP 连续特征回归                   | 无直接文本训练目标（间接继承 CLIP 语义）        |
| [[(2023 arXiv) ONE-PEACE Exploring One General Representation Model Toward Unlimited Modalities\|ONE-PEACE]] | 跨模态对齐对比 + 模态内去噪对比            | 跨模态对齐对比 + 模态内去噪对比（并扩展至音频） |
| [[(2025 CVPR) Multimodal Autoregressive Pre-training of Large Vision Encoders\|AIMv2]]                       | 自回归像素回归（MSE）                      | 自回归 Text Token 预测（CE）                    |

## 大规模视觉自监督｜甩掉文本拐杖，纯图像能打到什么高度？

前面聊了半天的 CLIP 及其一众魔改亲戚，本质上都在抱“文本配文”的大腿。可一旦走出互联网自然图像舒适区，迈进**医学影像、遥感卫星、显微细胞或天文观测**的领地，高质量配文立马成了奢侈品——谁没事给几千万张病理切片和卫星图逐张写 caption 啊？

于是问题绕回了原点：**彻底扔掉文字和人工标签，光靠图像自己跟自己玩，能不能硬生生炼出跟 CLIP 掰手腕、甚至反杀它的视觉基础模型？**

### 走出 ImageNet 温室：拿一亿张野生图试水

早期自监督都在 ImageNet 这座“干净温室”里过家家（物体居中、类别均衡、构图讲究）。真要往基模方向走，第一步就得把模型扔进鱼龙混杂的互联网野生图里经风雨：

- **[[(2016 CACM) YFCC100M The New Data in Multimedia Research|YFCC100M]]** 先给全社区递上了第一块像样的“野生试炼场”——包含约 1 亿条 Flickr 公开媒体记录（其中绝大部分是图片，附带少量视频与元数据）。对纯视觉 SSL 来说，完全可以无视它的文字和标签，直接拿这上亿张构图随意、概念极度长尾的野生图像来检验算法到底扛不扛造。
- **[[(2019 ICCV) Scaling and Benchmarking Self-Supervised Visual Representation Learning|Scaling SSL]]** 拿着 YFCC100M 做了一场扎实的“压力测试”：把拼图（Jigsaw）、上色（Colorization）等早期自监督代理任务，系统性地套在不同体量的数据集和 CNN 容量上跑分。核心结论很清醒——**在 ImageNet 上刷出高分不算真本事，能吃下复杂野生分布、随数据和算力同步涨分，才是通往通用基模的入场券。**
- **[[(2019 ICCV) Unsupervised Pre-Training of Image Features on Non-Curated Data|DeeperCluster]]**（又是 FAIR 巴黎原班人马：Mathilde Caron、Piotr Bojanowski、Julien Mairal、Armand Joulin）则把自家的 DeepCluster 直接拉进了近亿张 YFCC100M 野生图里。面对海量无整理数据，单层平坦 K-means 既算不动又极容易塌成畸形簇，于是作者改成**层次化聚类**（先分大类、再在组内细分），并把当时好使的 **RotNet 旋转预测**拼了进去——模型一边猜图转了多少度，一边猜它归哪个簇，随着表征变强再定期重算聚类伪标签。

### SEER 家族：CNN 时代“硬吞十亿野生图”的暴力美学

试水成功之后，Meta FAIR 干脆一脚油门踩到底，决定试试**完全不筛数据、直接上十亿级野生图 + 百亿级 CNN** 能撞出什么火花：

- **[[(2021 arXiv) Self-supervised Pretraining of Visual Features in the Wild|SEER]]**（SElf-supERvised）直接从网上随机捞了约 **10 亿张**未经筛选的 Instagram 图片，把 **SwAV** 的在线聚类（多视图增强 + 可学习 Prototypes + Sinkhorn–Knopp 均衡分配）硬塞进高达 **13 亿参数**的大型 RegNetY 里狂训。不用预先定类别，不用配文，也不挑数据，硬生生证明了判别式 SSL 能扛住十亿级野生数据的冲刷。
- **[[(2022 arXiv) Vision Models Are More Robust And Fair When Pretrained On Uncurated Images Without Supervision|SEERv2]]** 更是把这台 CNN 巨兽一路扩到了惊人的 **100 亿参数**（RegNetY-10B）。除了卷传统分类，这篇工作重点把目光投向了分布偏移鲁棒性、地理多样性、模型公平性以及细粒度检索——并给出一个极有说服力的结论：当模型不再被 ImageNet 那套偏西方、偏日常物体的人工词表锁死时，学出来的表征在真实世界里明显更抗偏、更公平。

### 数据不是乱塞就行：Divide and Contrast 的“分班教学”

SEER 证明了“硬吞野生图”能跑通，但很快有人提出异议：**无脑往锅里倒大杂烩，真的划算吗？**

想想对比学习的脾气：如果一个 batch 里同时塞了猫、跑车、摩天大楼和汉堡，模型眯着眼睛看一眼颜色轮廓就能轻松分清，根本懒得学深层细节；可要是把一个 batch 全塞满**不同品种的猫**，模型瞬间就得睁大眼睛去死抠耳型、毛色和脸部结构。

- **[[(2021 ICCV) Divide and Contrast Self-Supervised Learning From Uncurated Data|DnC]]**（Divide and Contrast）把这套“分班教学、因材施教”的直觉做成了标准流水线：先在全量野生数据上训一个 Base Model 抽特征，用 K-means 把图分成若干语义相近的“专业班”（比如全动物班、全建筑班）；接着给每个班单独训一个专攻细粒度辨别的自监督 Expert；最后再把 Base Model 的通识功力和各路 Expert 的偏科绝活，通过特征蒸馏融回同一个统一模型里。

  DnC 敲响了一个极其重要的转折钟声：**在纯视觉 SSL 里，怎么组织与筛选数据（Data Curation），和盲目堆数据量一样重要。**

### DINOv2：精挑细选的“数据策展” + 全局局部双修

如果说 SEER 是 CNN 时代硬吞野生图的终极绝唱，那 **[[(2024 TMLR) DINOv2 Learning Robust Visual Features without Supervision|DINOv2]]** 就是把“数据策展 + ViT 扩容 + 联合自监督”焊成一代传奇的转折点。

首先是数据配方大升级：DINOv2 不再闭着眼睛吞野生图，而是用预训练视觉编码器给十几亿互联网图片抽特征，先狠狠去重，再以 ImageNet、Google Landmarks 等精选数据集为“种子锚点”做相似图像检索（辅以部分聚类采样），硬生生筛出了一套约 **1.42 亿张图**的高纯度口粮——**LVD-142M**。（顺便埋个伏笔：这套高度依赖“种子数据集”的检索法质量虽高，却也埋下了后来难以继续无上限扩容的隐患，这才倒逼出 DINOv3 改用全自动层次聚类采样去筛 16.89 亿张图。）

在训练目标上，DINOv2 直接打出了后来沿用到 DINOv3 的“黄金三件套”：
  - **DINO Loss**：图像级全局自蒸馏，让 Student 跨视图去对齐 EMA Teacher 的全局原型分布。
  - **iBOT Loss**：Patch 级掩码潜空间重建，让 Student 在被遮蔽的位置上追 Teacher 的局部原型分布。
  - **KoLeo Loss**：均匀性正则化，把不同样本的特征在空间里尽量推散铺匀，防止扎堆塌缩。

配上一头 1.1B 参数的 ViT-g 教师再蒸馏出一众小号学生，DINOv2 不仅在分类和检索上杀得有来有回，更在**语义分割、单目深度估计和局部特征匹配**等密集任务上展现出断层优势——它第一次让全行业意识到：**纯视觉自监督模型不靠一行文字，也能在大量视觉任务上正面硬刚甚至干翻公开 CLIP。**

### Web-DINO：把纯视觉 SSL 直接推上 7B，究竟行不行？

即便 DINOv2 已经这么猛了，多模态圈依然流传着一个挥之不去的疑问：*纯视觉 SSL 在 VQA 这类多模态理解任务上老干不过 CLIP，到底是因为缺了语言监督，还是纯粹因为 DINOv2 吃的数据太少、模型太小？*

- **[[(2025 ICCV) Scaling Language-Free Visual Representation Learning|Web-SSL / Web-DINO]]** 决定来一场绝对公平的“同场竞技”。作者直接拉来 **MetaCLIP** 同源的互联网数据池，把配文全删掉只留图片，硬生生把纯视觉自监督（包括 DINOv2 路线的 **Web-DINO** 和掩码重建路线的 **Web-MAE**）一路扩到了 **7B 参数**。结果直接打破了迷思：**当模型容量和训练数据对齐到同一量级后，纯视觉 SSL 在多种 VQA 和经典视觉基准上完全能打平甚至超越 CLIP！**

  但反转紧随其后——正如 DINOv3 论文后面的深度体检所揭示的：Web-DINO 7B 虽然在全局任务上风光无限，可一拉去测**密集特征（Dense Features）** 就露了怯，局部表征质量甚至出现明显短板。这也彻底印证了 DINOv3 的核心痛点：**把 DINOv2 直接无脑扩到 7B，救不了长训之后的密集特征退化。**

### Franca：开放数据 + 套娃聚类 + 剥离位置偏置

同样瞄准大规模纯视觉 SSL，**[[(2026 CVPR) Franca Nested Matryoshka Clustering for Scalable Visual Representation Learning|Franca]]** 走了一条对开源社区极其友好的路线（基于 ImageNet-21K 与 ReLAION-2B 子集训练，把数据配方、训练代码和权重全盘开源），并且一口气捅破了现有聚类 SSL 的三个隐蔽痛点：

- **Nested Matryoshka Clustering（嵌套套娃聚类）**：给一堆汽车照片聚类，可以按品牌分、按车型分，也能按颜色分。传统方法只给一个固定大小的原型空间，所有粗细粒度全挤在一块儿打架。Franca 干脆把编码器输出的 $d$ 维特征向量：

  $$
  z = [z_1, z_2, \ldots, z_d]
  $$

  像俄罗斯套娃一样切出不同长度的前缀子空间：

  $$
  z_{1:d/4}, \qquad z_{1:d/2}, \qquad z_{1:d}
  $$

  分别送进各自独立的投影头和不同原型数量的聚类头里——短前缀管粗粒度大类，全维度抠细粒度差异，各司其职、互不扯皮。
- **CyclicMask**：在掩码图像建模时对可见区域做随机循环平移，打破空间边缘和中心位置总被固定遮蔽或固定可见的统计偏见。
- **RASA（Removal of Absolute Spatial Attributes）**：在后训练阶段专门把 patch 特征里掺杂的“绝对空间坐标信息”线性剥离出去——让特征只忠于“这块是什么物体”，不再死死绑定“这块在画面左上角还是右下角”。

---

## 小结｜站在三条路线的交汇处看 DINOv3

把这一整篇浩浩荡荡的视觉基础模型演进史收个尾，你会发现过去十几年所有的内卷，本质上就沿着**三条相互交叉的大动脉**展开：

1. **全监督预训练**：从 AlexNet、VGG、ResNet 一路卷到 ViT 和 220 亿参数的 ViT-22B，靠铁一般的实验证明了“大架构 + 大数据”的暴力美学；但终究绕不开人工标注的成本死胡同和封闭词表天花板。
2. **弱监督与多模态预训练**：从早期的词袋、Hashtag 到 CLIP、SigLIP、CoCa、BEiT-3、AIMv2 和 Perception Encoder，成功借自然语言砸碎了固定类别表；但在科学影像等“无文场景”束手无策，且全局图文对齐天生容易偏科、亏待局部密集特征。
3. **大规模纯视觉自监督**：从 DeeperCluster、SEER 一路演进到 DINOv2、Web-DINO 和 Franca，彻底证明了图像像素本身就藏着取之不尽的监督信号——既不用人工打标，也不用苦等配文。

| 学习范式 | 监督信号来源 | 核心优势与典型瓶颈 | 代表模型 |
|---|---|---|---|
| **Supervised Learning** | 人工/半自动类别标签 | 信号最直接；受限于标注成本与封闭词表 | AlexNet、ResNet、ViT、ViT-22B |
| **Weakly-Supervised / Multimodal** | Caption、Hashtag 等关联文本 | 开放词表、强全局语义；依赖配文且局部密集特征易偏科 | CLIP、ALIGN、SigLIP 2、PE、AIMv2 |
| **Self-Supervised Learning** | 跨视图对比、聚类、掩码重建等 | 零元数据门槛、跨领域通吃；超大模型长训易出现密集特征退化 | SEER、DINOv2、Web-DINO、Franca |

**DINOv3 稳稳站在第三条路线的最前沿。** 它的野心很明确：不靠标签，不靠配文，单凭一套精妙的自动数据策展、7B 级架构和纯视觉自监督目标，照样训出碾压级的通用视觉基模。

但就像前面 Web-DINO 已经踩过的坑、以及 Franca 用 RASA 试图修补的顽疾那样——当 ViT 越做越大、步数越训越长时，一个极其棘手的幽灵浮出了水面：**模型的全局语义还在一路飙升，但局部密集特征（Dense Features）却在悄悄变糊、变乱，甚至被奇怪的高范数伪影（artifacts）和绝对位置偏置搅得一团糟。**

怎么把 ViT 里这团乱麻理顺，让 70 亿参数的巨兽在狂训 100 万步后依然吐出刀锋般锐利的密集特征图？这就正式引出了 DINOv3 Related Work 的最后一章，也是通往 Gram anchoring 的终极前奏：**Dense Transformer Features**。
