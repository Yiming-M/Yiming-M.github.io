---
title: "手撕 DINOv3（一）：研究背景与核心动机"
description: "深入拆解 DINOv3 的研究背景、核心问题与方法动机。"
date: 2026-11-13
updated: 2026-11-13
series: "手撕 DINOv3"
series_order: 1
tags:
  - ai/deep-learning
  - ai/computer-vision
  - ai/self-supervised-learning/DINOv3
slug: "dinov3-01"
publish: true
source: "随笔/手撕 DINOv3/手撕 DINOv3 ：01 – 摘要与引言.md"
---

## 写在前面

[[(2025 arXiv) DINOv3|DINOv3]] 自 2025 年 8 月横空出世以来，在计算机视觉各个赛道几乎杀疯了，颇有种“降维打击”的架势。更有意思的是，虽然作者团队明说了它的主力预训练数据集 **LVD-1689M** 是从大约 170 亿张 Instagram 公开帖子图片里精筛出来的（大概率满屏都是猫猫狗狗、风景和网红打卡照），但笔者抱着试试看的心态拿它在**医学影像**上跑了一圈 linear probing，结果直接把我给看傻了——效果意外地给力 💪！ 

从 X 光（RSNA-Pneumonia 图像分类）、超声（BUSI 病灶分割），一路测到 CT（AbdomenCT-1K 3D 器官分割）和 MRI（PI-CAI 病灶检测），跨越四大模态，DINOv3 愣是全都稳稳接住了，一个比一个能打。这波硬核实力直接把我圈粉了。索性开个长坑系列，边啃论文边写笔记，看看 Meta 这群炼丹大师到底往锅里放了什么秘方。

![[AQNSeRC9WFZk11lhl4BUzaQZh4Lj5jQ5OEVMB2iJLKoj9wSYZWhbWhuqEeEbYx6XgOSacjknkoLJNNR8YgZGaKRI.mp4]]

## 摘要

摘要开篇先给自监督学习（Self-Supervised Learning, SSL）定了个高大上的调子：不需要人工苦哈哈地打标签，天然就适合把数据和模型往死里做大；紧接着顺手亮明了这套单一算法横跨的图像光谱——从日常的**自然图像**一路干到天上的**航拍/卫星图像**。 

铺垫完，学术界保留节目“自夸环节”准时上线。作者先给自家工作盖了个章叫 `"a major milestone"`（行吧，看在医学影像这么能打的份上，这句我认了），紧接着又来了一句经典论文八股：`"simple yet effective"`——等会儿，有效性我举双手赞成，但对着一整套 170 亿图的数据清洗、7B 模型定制优化、Gram 锚定加多学生并行蒸馏的庞大工程，你管这叫 **simple**？Meta 的“简单”大概和普通实验室的“简单”不在同一个维度。

吐槽归吐槽，摘要里梳理的三大核心贡献倒是非常干脆利落： 
1. **做大做强（Scaling）**：数据池子更大且更讲究清洗配方，模型尺寸也直接拉爆，一路优化稳住训练。
2. **引入 Gram anchoring**：一针见血地治好了困扰 SSL 圈多年的顽疾——大模型长训之后，密集特征图（dense feature maps）越训越糊、越训越退化。论文里最直观的惨案就是：ImageNet 分类精度还在一路高歌猛进，隔壁 Pascal VOC 的语义分割已经开始偷偷掉分了。
3. **贴心售后服务（Post-hoc Strategies）**：先剧透一下，主干模型是个 70 亿（7B）参数的显存杀手；训完这头巨兽之后，作者又打包送上了一套高分辨率适配、小模型蒸馏和文本对齐的后处理组合拳，主打一个“巨兽我来训，你拿小号直接用”。

## 引言

引言一上来就直奔主题：自监督学习（SSL）是训练视觉基础模型（foundation model，圈内爱称「基模」）的一把好手。它不吃人工标注，直接从原始像素里榨取训练信号，靠的是视觉世界里天然的**模式共现规律（natural co-occurrences）**——比如在一张人脸照片里，眉毛、眼睛、鼻子和嘴巴的位置关系几乎是刻在物理规律里的。

![[Pasted image 20261113103656.png|让 ChatGPT 仿照 Darren Coffield 的 Masters of Reality 系列风格生成的一张美女图像。|320]]

就拿上面这张人脸照片来举个例子。假设你手里只有这张干干净净的图，既没人给它配文字说明，也没人给它标过类别标签，还能拿来预训练吗？

- **全监督学习**（比如 [[(2023 ICML) Scaling Vision Transformers to 22 Billion Parameters|ViT-22B]]）直接摆手：没类别标签？那我罢工。 
- **基于文本的弱监督学习**（比如 [[(2021 ICML) Learning Transferable Visual Models From Natural Language Supervision|CLIP]] 和 [[(2025 NeurIPS) Perception Encoder The best visual embeddings are not at the output of the network|Perception Encoder]]）虽然松了点口，但同样得靠图文对过日子：好歹给我配段能和图对得上的文字吧？ 

但自监督学习就没那么多 P 事儿。只要有图，花样随便玩——比如把眼睛那一小块直接糊住，逼着模型盯着周围露出来的眼睫毛和眼睑，去猜被遮住那一小块的特征（具体都有哪些脑洞大开的出题方式，我们下一篇文献综述再细盘）。靠着这套“自己给自己出题”的本事，互联网上和科研仪器里海量既没配文、也没标签的原始图片，终于都能白嫖来当预训练口粮了。

SSL 还有一个让下游玩家极其上头的优点：**它不为某一个特定任务（分类、分割、检测等）量身定制**（当然，代理任务本身还是得精心设计，题出得好不好直接决定模型练完是绝世高手还是人工智障）。正因为不偏科，它学出来的通用表征既抗分布偏移，又兼顾全局语义和局部几何。 

说到这儿，作者顺理成章地又把前作 [[(2024 TMLR) DINOv2 Learning Robust Visual Features without Supervision|DINOv2]] 拎出来狠狠夸了一通——核心意思就是：看看我哥，**冻住整个 backbone 一行权重都不微调**，单靠一套通用特征就能跨任务、跨领域一鱼多吃，linear probing 和各种复杂理解任务都强得离谱 blabla。

为了证明“无元数据场景全靠 SSL 救场”不是吹牛，作者一口气列举了六个硬核科学领域的成功案例——细数一下，里面竟然足足有**四篇**直接抱上了 DINOv2 的大腿：

- **组织病理学**。[[(2024 Nature Medicine) A foundation model for clinical-grade computational pathology and rare cancers detection|Virchow]] 直接照搬 DINOv2 的训练配方，把大约 150 万张全视野病理切片（WSI）切成海量小图块喂给 ViT 预训练。到了癌症检测时，再把同一标本的所有图块特征汇总起来做诊断，连罕见癌症都能精准拿捏。 
- **生物学**。[[(2025 Scientific Reports) Self-supervision advances morphological profiling by unlocking powerful image representations|Kim et al.]] 把初代 [[(2021 ICCV) Emerging Properties in Self-Supervised Vision Transformers|DINO]]、[[(2020 ICML) A Simple Framework for Contrastive Learning of Visual Representations|SimCLR]] 和 [[(2022 CVPR) Masked Autoencoders Are Scalable Vision Learners|MAE]] 拉到细胞显微图像（Cell Painting）上同台竞技，用来提取细胞形态学特征（结果最后跑赢传统工具链的头牌还是 DINO）。 
- **医学影像**。[[(2025 Nature Machine Intelligence) Exploring scalable medical image encoders beyond text supervision|RAD-DINO]] 走的是“站在巨人肩膀上继续炼丹”路线：直接从预训练好的 DINOv2 ViT-B 权重起步，在海量胸部 X 光片上继续做纯图像自监督训练，甩开放射科报告文本照样打得有声有色。 
- **遥感**。这里列了两篇：[[(2022 NeurIPS) SatMAE Pre-training Transformers for Temporal and Multi-Spectral Satellite Imagery|SatMAE]] ~~与 DINO 家族模型毛线关系都没有~~ 走的是 MAE 路线，靠遮住多光谱/时序卫星图像再重建来学特征；而 [[(2024 RSE) Very high resolution canopy height maps from RGB imagery using self-supervised vision transformer and convolutional decoder trained on aerial lidar|Tolan et al.]] 则是如假包换的“自家人”（其核心团队就在 DINOv3 作者列表里，顺手给自己打了个硬广）——用 DINOv2 的方法在 1800 万张卫星图上预训练编码器，随后直接冻住，仅拿机载激光雷达（LiDAR）数据训了个解码器来预测森林树冠高度。 
- **天文学**。[[(2024 MNRAS) AstroCLIP A Cross-Modal Foundation Model for Galaxies|AstroCLIP]] 先用魔改版 DINOv2 配方训好星系图像编码器，再把星系的光学图像特征和同一星系的光谱特征对齐到同一个潜空间里，硬生生把视觉 SSL 干到了星辰大海。 
- **高能粒子物理**。[[(2022 SciPost Physics) Symmetries, safety, and self-supervision|JetCLR]] 甚至连传统像素图像都不玩了，直接拿着模拟的粒子喷注（jets）结合物理对称性做对比学习。作者把它拉来压轴，表面上是为了举一个 SSL 跨界高能粒子物理的硬核例子，实际上多少有点 ~~为了凑齐宇宙级牌面来凑数~~ 证明“只要没标签，从细胞到星系再到基本粒子，SSL 通通管杀管埋”的意思。

```ad-rem
title: 🍉 题外话：DINO 团队也玩起了版本迭代？
collapse: closed

光盯着 DINOv2 到 DINOv3 的架构升级和算力狂飙看，未免有点枯燥。不如顺手扒一扒背后的作者名单——模型在迭代，数据在扩容，**科研团队的排兵布阵同样在悄悄换血，而台下的故事，往往比论文里的消融实验还精彩。**

**🦖 第一幕：模型在自蒸馏，团队也在“老带新”**

2021 年初代 DINO 横空出世时，一作是 **Mathilde Caron**，身后站着 Hervé Jégou、Julien Mairal、Piotr Bojanowski、Armand Joulin 等一众 CV 圈老炮。到了 2023 年的 DINOv2，三位共同一作换成了 [**Maxime Oquab**](https://scholar.google.com/citations?user=5vteYV8AAAAJ)、[**Timothée Darcet**](https://scholar.google.com/citations?user=G4qOJQEAAAAJ) 和 [**Théo Moutakanni**](https://scholar.google.com/citations?user=nN2MKGwAAAAJ)。再到 2025 年的 DINOv3，冲在最前排的五位主力（同时包揽了五位通讯作者）又更新成了 [**Oriane Siméoni**](https://scholar.google.com/citations?user=PC7ELtEAAAAJ)、[**Huy V. Vo**](https://scholar.google.com/citations?user=gIf5VqUAAAAJ)、[**Maximilian Seitzer**](https://scholar.google.com/citations?user=3eo5KlIAAAAJ)、[**Federico Baldassarre**](https://scholar.google.com/citations?user=0iy5EucAAAAJ) 和 [**Maxime Oquab**](https://scholar.google.com/citations?user=5vteYV8AAAAJ)。

有意思的是，**DINOv2 和 DINOv3 凑巧各有 26 位作者，但两边重合的正好只有 12 位**——这换血幅度，堪比豪门球队换了半套首发，结果下赛季照样卫冕夺冠。仔细看名单，秘诀其实一目了然：Maxime Oquab 连续两代稳坐前排，Huy V. Vo 也从二代第四作者一路扛起了三代大梁，连二代的另两位一作都还在名单里压阵；而 [**Piotr Bojanowski**](https://scholar.google.com/citations?user=lJ_oh2EAAAAJ)、[**Hervé Jégou**](https://scholar.google.com/citations?user=1lcY2z4AAAAJ) 和 Julien Mairal 这几位“三朝元老”更是从头到尾稳如泰山。看来 DINO 家族的杀手锏不止是模型里的 **Self-Distillation**，还有一套炉火纯青的团队经验“代际蒸馏”。（当然，论文署名顺序不能直接和组织职级划等号，但顺着名单看下来，这支队伍的传承脉络确实清晰得惊人。）

**🥐 第二幕：顺藤摸瓜，这只恐龙原来是法国户口**

沿着作者履历再深挖一层，一个藏不住的地理规律浮出水面：**DINO 系列的核心火力，从头到尾都扎根在 Meta FAIR Paris（巴黎人工智能基础研究实验室）。** 这间 2015 年成立的实验室是 Meta 在欧洲的王牌研究重镇，Meta 早在 [2023 年 6 月的官方文章](https://about.fb.com/news/2023/06/a-spotlight-on-the-four-emea-tech-hubs-pioneering-metas-ai-research-around-the-world/) 里就专门把 DINOv2 拎出来当过巴黎分部的门面担当。所以，DINO 压根不是什么硅谷空降兵，人家打娘胎里就是纯正的巴黎血统。

更绝的是团队成员之间的“旧日羁绊”。DINOv3 的一作 Oriane 和二作 Huy，早在 2021 年就联手搞过 [[(2021 BMVC) Localizing Objects with Self-Supervised Transformers and no Labels|LOST]]——当时两人都与巴黎的自动驾驶研究机构 Valeo.ai 有合作，而 LOST 干的正是拿初代 DINO 的自监督特征做无标注目标定位。换句话说，**早在 DINOv2 还没影儿的时候，DINOv3 的两位头号主力就已经在用初代 DINO 搞事情了。** 缘分还没完：2022 年 Oriane 还曾受邀担任过 Huy 博士答辩委员会的委员；到了 2024 年 9 月，她正式加入 Meta FAIR 的 DINO 团队，次年便以第一作者身份端出了 DINOv3。从 Valeo.ai 到 Meta FAIR，从 LOST 到 DINOv3，巴黎的视觉自监督圈，真就主打一个“兜兜转转还是你”。

**🧀 第三幕：一封离职感言，意外揭开恐龙饲养员的日常**

DINOv3 四作 Federico Baldassarre 的轨迹同样自带故事感。他原本在瑞典 KTH 皇家理工学院读博，2023 年 9 月专程搬来巴黎，加入 Meta FAIR 的 DINO 团队做博后。短短两年间，他一口气刷出了 [[(2025 TMLR) Cluster and Predict Latent Patches for Improved Masked Image Modeling|CAPI]]、[[(2025 CVPR) DINOv2 Meets Text A Unified Framework for Image- and Pixel-Level Vision-Language Alignment|dino.txt]]、[[(2025 arXiv) Back to the Features DINO as a Foundation for Video World Models|DINO-world]] 和 DINOv3 等一连串硬核成果，研究版图从纯视觉表征一路扩张到图文对齐和世界模型。

2025 年离开 Meta 时，Federico 发了一篇信息量拉满的 [LinkedIn 离职感言](https://www.linkedin.com/posts/federicobaldassarre_today-marks-my-last-day-of-postdoc-at-meta-activity-7376732469187874816-x2N-)，顺手把 DINO 团队的内部运转模式给“剧透”了：团队的两位掌舵人——也正是稳坐 DINOv3 最后两个压轴作者位的 **Piotr Bojanowski 和 Patrick Labatut**——被他戏称为团队的 *Yin and Yang*（阴与阳）：一个偏重科研探索，一个专攻工程落地，严丝合缝地打配合。这简直完美解释了 DINO 系列的独特气质：论文里是优雅简洁的 Self-Supervised Learning，论文背后则是 170 亿图数据清洗、分布式训练和算力调度的硬核重工业。毕竟，**想把 ViT 怼到 70 亿参数还不翻车，光靠纸上的数学公式可不够，总得有人负责让几百张 GPU 别冒烟。**

感言里还藏着不少可爱的实验室日常：Huy 被封为「汤大厨」，Maximilian 是「挑剔好代码的鉴赏家」，Oriane 则是他的头脑风暴搭档；至于团建项目，画风更是法式得离谱——做玻璃生态瓶、拼乐高埃菲尔铁塔、亲手摆奶酪拼盘……果然是**白天训 DINO，晚上品 Cheese，科研与法式松弛感两手都要硬**。不过，Federico 离开 Meta 后并没有告别巴黎：根据他的[个人主页](https://baldassarrefe.github.io/)，他在 2025 年 12 月加入了同样扎根巴黎的 **Mistral AI**，继续深耕多模态基础模型。恐龙不养了，改去追“米斯特拉尔风”（Mistral 本意正是法国南部的一种强风）。

**✈️ 第四幕：公司换了一茬，巴黎朋友圈纹丝不动**

Federico 绝不是唯一一位“换厂不换城”的 DINO 核心成员。初代 DINO 与 DINOv2 的灵魂人物之一 [**Armand Joulin**](https://scholar.google.com/citations?user=kRJkDakAAAAJ) 曾是 FAIR 的资深研究负责人，2023 年离开 Meta 后先在 Apple 短暂驻足（顺手还拉上同样从 FAIR 过去的 Alaaeldin El-Nouby 联手端出了初代 AIM），随后便转战 Google DeepMind——而他的办公地点，**依然在巴黎**。初代 DINO 一作 Mathilde Caron 如今也已加入 Google DeepMind Paris。

最妙的彩蛋藏在 2025 年 12 月发表的 [[(2025 PLOS Computational Biology) Cell-DINO Self-supervised image-based embeddings for cell fluorescent microscopy|Cell-DINO]] 里：论文作者栏中，Mathilde Caron 和 Armand Joulin 的署名已经是 `Google DeepMind, Paris, France`，可跟他们并肩出现在同一篇论文里的，还有 Théo Moutakanni、Camille Couprie 和 Piotr Bojanowski 这几位 Meta FAIR 的老战友。

说白了，工牌可以换，公司可以跳，但**只要大家还泡在塞纳河畔的同一个学术圈里，这群人照样能凑在一块儿接着把 DINO 玩出花来。**
```

DINOv2 虽然靠一堆精妙的启发式配方，好歹把训练不稳定和表征坍塌（collapse）给按住了。但 Meta 团队一脚油门往下踩，想把模型做得更大、训得更久时，锅里立马又冒出了三个让人头秃的新问题：

1. **图海捞针，怎么挑？** 手里攒了一大堆无标注的野生图片，怎么从中筛出真正对预训练有用的“高质量口粮”，而不是给模型硬喂一堆垃圾重复图？
2. **还没开跑，先算命？** 以前标配的余弦学习率调度（cosine schedule），要求开训前必须先拍脑袋定死总步数，好让学习率精准降到终点。可数据量一上天，谁能在开跑前算准到底训多少步才算吃透？
3. **怎么越训越久，密集任务反而越训越傻？** 作者在比 ViT-Large（约 3 亿参数）更大的模型上撞见了一桩怪事：只要把训练步数拉长，patch 特征的相似度图就会越变越糊、越变越乱，密集预测性能一路阴跌——直接把 scaling DINOv2 的红利给吃干抹净了。

为了把这三个坑一口气填平，DINOv3 带着三大目标正式登场。

### 强大的多面手

![[Pasted image 20261113134926.png]]

DINOv3 想在两条战线上把“全能”二字写进 DNA：

- **一（特征）图多用，彻底摆烂不微调。** 理想中的视觉基模，应该做到一张图只过一遍冻结的骨干网络（frozen backbone），吐出来的同一份通用特征就能直接喂给分类、分割、检测等各路任务头，而且战绩照样能和那些精调过的专用模型掰手腕。省下的推理算力，放到边缘端简直是救命稻草。
- **一套配方，跨界通吃。** 因为完全不挑食、不依赖任何 metadata，这套自监督流水线既能啃互联网自然图像，也能直接拉去啃科研领域的观测影像。比如图 1(d) 里在航拍影像上训出来的 DINOv3，把每个 patch 特征用 PCA 压成三个维度映射成 RGB 一画，农田绿地、道路和房屋的边界清晰得简直像手工描过线一样。

### Gram anchoring 带来的高质量特征图

![[Pasted image 20261113154124.png|DINOv3 封神图。仅通过 SSL，模型就可以分辨清楚哪些看上去像香蕉、南瓜、哈密瓜、橘子。]]

DINOv3 既想要又想要：
- 一边在高层语义理解上大杀四方；
- 一边还得产出极其干净的密集特征图（dense feature maps），让深度估计、3D 关键点匹配这类几何任务拿来就能直接开干（顶多做点轻量后处理）。

麻烦在于，**“懂全局”和“抠局部”在优化时天然打架**。模型一变大、步数一拉长，全局语义目标就容易喧宾夺主，结果就是全局表征一路狂飙，密集特征却悄悄坍塌退化。为了拉住这匹脱缰的野马，作者掏出了本篇最核心的算法创新——**Gram anchoring** 损失，专门负责稳住密集特征的质量。

需要提前划个重点：为了算这个 Gram anchoring 损失，DINOv3 专门请出了一位独立的 **Gram 教师**——它并不是主循环里那个实时更新的 EMA 教师，而是直接把**训练早期（密集特征还非常干净时）的教师检查点**请回来当“定海神针”。

```ad-que
collapse: closed

等会儿，这里我先打个问号：全局涨分、局部掉分，会不会本质上只是两个损失的权重没平衡好？Gram anchoring 数学上确实优雅，但真的非上不可吗？Anyway，论文第 4.2 节只轻描淡写地说了一句“DINO 和 iBOT 的平衡不稳定”，压根没放出不加 Gram anchoring、纯靠调两者权重比例的消融实验。
```

### DINOv3 大家庭

![[Pasted image 20261113155547.png|DINOv3 家族的性能。]] ^1bnhkq

靠 Gram anchoring 疏通了 scaling 的任督二脉之后，作者总算放开手脚训出了一头 **7B（精确为 6.7B）参数**的旗舰巨兽。当然，Meta 也很清楚普通实验室的显存根本供不起这尊大佛，于是紧接着用知识蒸馏一口气端出了覆盖各种算力预算的全家桶：

- **ViT 系列**：Small (21M)、定制版 Small+ (29M)、Base (86M)、Large (300M)，以及定制版 Huge+ (840M)。
- **ConvNeXt 系列**：Tiny (29M)、Small (50M)、Base (89M)、Large (198M)，专治各种偏爱卷积、讲究量化的端侧部署场景。

最香的发现来了：经过 7B 大老师手把手教出来的 **ViT-Large**，在大量任务上的表现居然已经和老师非常接近！翻译成人话就是——**咱们普通玩家老老实实抱走 ViT-Large 就够横着走了，真没必要硬扛 7B 去烧卡。**

```ad-que
collapse: closed

等等，我眼神没出问题吧？放大看 [[手撕 DINOv3 ：01 – 摘要与引言#^1bnhkq]] 里的 (a) Semantic segmentation (ADE20k)，忽略最左侧的 ViT-S 和 ViT-S+ 两个小点，从左往右数第五个蓝点（ViT-H+）比起第四个蓝点（ViT-L），性能怎么反倒略微往下掉了一丢丢？（剧透一下：后面翻到 Table 14 一核对，还真是 54.8 vs 54.9，差了 0.1 个点，连 DAVIS 和 SPair 也是 L 小胜 H+，看来 ViT-L 确实是性价比之王了。）
```

```ad-important
collapse: closed

蒸馏小模型时，作者直接沿用了 DINOv3 第一阶段预训练的 DINO、iBOT 和 KoLeo 三件套，核心改动只有两处：
- 出标准答案的老师直接换成了已经训好的 **7B 旗舰模型**，权重彻底冻结，不再搞 EMA。
- 老师看完整无遮蔽的全局裁剪，学生沿用第一阶段的 iBOT 机制（部分全局裁剪 patch 会被随机遮蔽，在遮蔽位置跟老师对答案）。由于小模型蒸馏阶段并没有观察到 patch 特征退化，所以干脆省掉了 Gram anchoring；练完 100 万步后，再补上 250k 步的学习率余弦冷却和高分辨率适配，完美收工。
```

### 贡献总结

把引言末尾作者列出的四大贡献压缩成一份“省流版攻略”，整个 DINOv3 的流水线长这样：

1. **精挑细选的“数据自助餐”**。借用 [[(2024 TMLR) Automatic Data Curation for Self-Supervised Learning A Clustering-Based Approach|Vo et al.]] 的层次聚类自动清洗法，先把海量网络图片按视觉特征分组，再从各组里均衡抽样（攒出 16.89 亿张图的 LVD-1689M），防止网红热门概念把冷门概念挤死；同时再混入检索筛选集和公开数据集，训练时还专门留出约 **10%** 的纯 ImageNet-1k 均质 batch 来提分。
2. **把 ViT 怼到 7B，且彻底甩掉余弦“倒计时”**。前两代 DINO 的 ViT 用的都是可学习的绝对位置编码，到了 DINOv3 直接升级成沿横纵双向计算的 **axial RoPE**，训练时还会对坐标范围做随机缩放（RoPE-box jittering），逼着模型对各种分辨率和长宽比都处变不惊。主预训练一口气跑了 100 万步，预热（warmup）结束后，学习率、权重衰减和教师 EMA 动量统统保持恒定——开跑前再也不用给余弦曲线算命定终点了，只要指标还在涨就能接着训。
3. **上 Gram anchoring 抢救密集特征**。为了治好长训后密集特征图变糊的毛病，DINOv3 在 100 万步之后开启精调阶段，把训练早期干净的教师检查点请出来当 Gram 教师（后续定期同步更新），只约束学生对齐同一张图里 patch 之间的两两相似关系矩阵，不强行锁死特征本身。这一针下去，相似度图立马清澈见底，分割、深度估计等密集任务满血复活。
4. **高分辨率适配 + “一师多徒”并行蒸馏**。先加一轮混合尺寸的高分辨率后训练，让模型直接具备外推到 4K 超高分辨率的能力；最后把 7B 老师冻住，拉起一套**单教师多学生并行蒸馏**流水线——同一批图，7B 巨兽只需吭哧吭哧前向推理一遍，吐出来的特征直接广播给好几个不同尺寸的学生同时分着用，把最贵的教师算力压榨到了极致。

```mermaid
flowchart TD
    data["准备训练数据<br/>聚类/检索筛选网络图像，混入 10% ImageNet-1k"]
    pretrain["ViT-7B 主预训练 · 100 万步<br/>DINO + iBOT + KoLeo · 恒定超参 · EMA 教师"]
    early["早期 EMA 教师检查点"]
    gram["Gram anchoring 精调<br/>在原有损失上加入 patch 相似关系约束"]
    highres["高分辨率适配<br/>混合输入尺寸，保留 Gram anchoring"]
    teacher["训练完成的 ViT-7B"]
    distill["多学生并行蒸馏（+ 冷却与高分适配）<br/>冻结 7B，多学生共享教师输出<br/>沿用 DINO、iBOT、KoLeo，无 Gram"]
    models["各尺寸 ViT (S/S+/B/L/H+) 与 ConvNeXt"]

    data --> pretrain --> gram --> highres --> teacher
    pretrain -.-> early
    early -.->|初始化 Gram 教师| gram
    teacher --> distill --> models
```
