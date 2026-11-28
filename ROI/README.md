# ROI：可以迭代改进的小模型与场景模型

本页是一份研究方向清单：梳理大模型可以帮助改进哪些小模型、领域模型和场景模型。参考 Hugging Face 的[任务分类](https://huggingface.co/tasks)与常见开源模型路线；不是模型排行榜，也不要求现在下载、训练或部署。

这里的“小模型”指适合在有限资源下开展实验的任务模型，不按同一个参数阈值定义所有领域。下列名字是模型家族或候选示例，具体型号、语言与大小在开展实验时再选。

## 1. 语音与音频

| 模型类型 | 做什么 | 常见模型或路线 |
| --- | --- | --- |
| **ASR：语音识别** | 语音转文字 | Whisper 小尺寸、Qwen3-ASR-0.6B、wav2vec 2.0、Conformer |
| **TTS：语音合成** | 文字生成语音 | VITS、Piper、SpeechT5、MMS-TTS |
| **VAD：语音活动检测** | 判断哪些时间段有人说话 | Silero VAD、小型卷积/循环网络 |
| **AED / SED：声音事件检测** | 检测咳嗽、笑声、门铃、警报等事件及时间位置 | PANNs、AST、CRNN；全片分类与时间定位需要区分 |
| **声学场景分类** | 判断办公室、街道、车内等环境 | 小型 CNN、音频 Transformer 分类器 |
| **KWS：关键词 / 唤醒词检测** | 识别唤醒词和固定语音指令 | DS-CNN、TC-ResNet、Speech Commands 分类器 |
| **LID：语言识别** | 判断音频使用什么语言 | ECAPA、MMS-LID |
| **说话人验证 / 识别** | 判断是否同一说话人，或在指定身份集合中识别 | ECAPA-TDNN、x-vector |
| **说话人日志化** | 标出谁在什么时间说话 | pyannote、说话人嵌入与聚类；属于组合链路 |
| **说话人变化检测** | 找到说话人切换位置 | 时序分类器、说话人嵌入差异检测 |
| **重叠语音检测** | 判断是否有多人同时说话 | 语音分段模型、时序分类器 |
| **SER：语音情绪识别** | 识别情绪或情感维度 | HuBERT / wav2vec 2.0 加分类头 |
| **副语言识别** | 识别笑、哭、叹气、语气及其他发声方式 | 音频编码器加多标签或时序分类头 |
| **语音增强 / 降噪** | 降低噪声、提高语音清晰度 | RNNoise、DeepFilterNet、MetricGAN+ |
| **语音分离** | 从混合录音中拆分不同说话人 | Conv-TasNet、SepFormer |
| **AEC：声学回声消除** | 抑制扬声器回声，保留近端人声 | 传统自适应滤波与小型神经回声消除模型 |
| **强制对齐 / 时间戳模型** | 给已知转录分配词或音素时间位置 | CTC 对齐、MFA、Qwen3 ForcedAligner |
| **标点与断句恢复** | 给 ASR 文本恢复标点和句界 | 小型 BERT / Transformer 序列标注器 |
| **语音质量评价** | 自动估计噪声、失真或主观听感 | DNSMOS、NISQA 等质量估计器 |
| **神经声码器** | 将声学表示转换成波形 | HiFi-GAN、轻量 Vocos 等路线 |

可研究的切入口：口音与噪声适配、边界漏检、长停顿误触发、稀有声音、多人混说、伪标签清洗、小样本训练、蒸馏、量化以及链路组合。说话人相关任务可优先使用授权数据和匿名说话人编号。

## 2. 文本、语言与检索

| 模型类型 | 做什么 | 常见模型或路线 |
| --- | --- | --- |
| **通用文本 classifier** | 内容、主题、类别判定 | DistilBERT、MiniLM、轻量中文编码器 |
| **情感分类** | 正负面、情绪与态度判断 | 编码器分类头 |
| **意图识别 / 路由** | 判断用户意图并选择对应工具或业务流程 | 小型分类器、句向量加分类头 |
| **NER：实体识别** | 提取人名、地点、机构和领域术语 | BERT-CRF、token classifier |
| **信息抽取** | 提取关系、事件与结构化字段 | 序列标注器、小型文本生成模型 |
| **Embedding：文本向量** | 语义相似度、聚类和召回 | MiniLM、E5、BGE 的小尺寸版本 |
| **Reranker：重排** | 对检索候选再次排序 | MiniLM cross-encoder、小尺寸 BGE reranker |
| **稀疏检索模型** | 生成用于词项检索的表示 | SPLADE 等学习式稀疏检索 |
| **抽取式问答** | 从给定材料中定位答案 | MiniLM / DistilBERT QA |
| **文本摘要** | 压缩长文本并保留关键信息 | 小尺寸 T5、领域摘要模型 |
| **机器翻译** | 将一种语言转换为另一种 | OPUS-MT / Marian、较小的多语言模型 |
| **纠错与规范化** | 修正拼写、转写错误，规范数字或术语 | 序列标注、小型 encoder-decoder、规则与模型组合 |
| **内容审核 classifier** | 识别垃圾内容、不当内容或业务违规 | 专用小型分类器 |
| **专用小语言模型** | 在限定领域生成、调用工具或输出结构化结果 | Qwen3-0.6B、SmolLM、其他小尺寸开放模型 |

可研究的切入口：领域难负例、类别不均衡、标签噪声、意图混淆、召回与排序错位、拒答校准、教师蒸馏，以及减少事实性错误。Embedding 和 reranker 的训练与评估应区分召回和排序职责。

## 3. 图像、视觉与文档

| 模型类型 | 做什么 | 常见模型或路线 |
| --- | --- | --- |
| **图像 classifier** | 判断图像类别或质量 | MobileNet、EfficientNet、轻量 ViT |
| **目标检测** | 找出物体位置和类别 | YOLO 小尺寸、DETR 小型变体 |
| **语义分割** | 给每个像素标类别 | SegFormer-B0、轻量 U-Net |
| **实例分割** | 区分同类物体的不同实例 | 小型实例分割网络 |
| **OCR：文字识别** | 图像中的文字转成文本 | PP-OCR、TrOCR-small |
| **文档布局分析** | 检测标题、段落、表格和阅读顺序 | 布局检测模型、LayoutLM 系列组件 |
| **表格结构识别** | 恢复行列、单元格和合并关系 | 专用表格检测与结构模型 |
| **姿态 / 关键点估计** | 定位人体或物体关键点 | 轻量姿态网络、关键点检测器 |
| **深度估计** | 从图像估计场景深度 | Depth Anything 小尺寸 |
| **目标跟踪** | 在视频中持续追踪物体 | 检测器与 ByteTrack 等跟踪算法组合 |
| **工业缺陷 / 视觉异常检测** | 找出少见缺陷和异常区域 | 小型视觉编码器、PatchCore 等特征方法 |
| **图像超分 / 去噪 / 修复** | 提升清晰度或修复退化图像 | 小型超分网络、U-Net、轻量恢复网络 |
| **视频动作识别** | 识别视频中的动作或活动 | 小型时空网络、视频分类器 |

可研究的切入口：特定设备和光照、低清晰度、长尾类别、漏检和误检、合成缺陷、主动标注及模型压缩。算法型组件可以作为可优化链路的一部分，不能都直接称为可微调神经模型。

## 4. 多模态与跨模态

| 模型类型 | 做什么 | 常见模型或路线 |
| --- | --- | --- |
| **图文 Embedding** | 文字检索图片、图片检索文字 | CLIP、SigLIP 的较小版本 |
| **图像描述** | 为图像生成说明 | BLIP-base、小型图文生成模型 |
| **视觉问答** | 结合图像回答问题 | 小型 VLM、编码器与问答头 |
| **文档问答** | 根据文档图像和文字回答问题 | OCR + 检索 + 小模型，或专用文档模型 |
| **音文 Embedding** | 用文本检索声音或进行音文匹配 | CLAP 等音文对比学习路线 |
| **音视频事件识别** | 结合画面与声音判断事件 | 音视频编码器与融合分类头 |

可研究的切入口：领域对齐、难负例、模态缺失、图文不一致、检索质量以及限制生成幻觉。多组件系统需要明确各组件与总资源的预算。

## 5. 时序、表格、推荐与预测

| 模型类型 | 做什么 | 常见模型或路线 |
| --- | --- | --- |
| **时间序列预测** | 预测销量、流量、能耗等未来数值 | Chronos-T5-tiny、小型 PatchTST、传统统计基线 |
| **时序异常检测** | 检测设备或业务指标异常 | 自编码器、小型时序网络、统计方法 |
| **时序分类 / 事件检测** | 判断传感器片段所属状态或事件 | 1D CNN、TCN、小型 Transformer |
| **表格分类 / 回归** | 根据结构化特征分类或预测数值 | LightGBM、XGBoost、小型 MLP、表格专用模型 |
| **推荐召回 / 排序** | 匹配用户与物品，排序候选 | 双塔、小型排序网络、树模型 |
| **图模型** | 节点分类、连接预测和关系建模 | GCN、GraphSAGE、小型 GNN |

可研究的切入口：时间漂移、样本缺失、长尾群体、负例构造、特征选择、概率校准和成本约束。时序任务须按时间切分，避免用未来信息优化过去预测。树模型和统计方法也能用于 ROI，但通常不属于 Hugging Face Transformers 模型；在此作为领域方向补充。

## 6. 场景任务怎么组合？

| 场景 | 可以组合的模型或组件 |
| --- | --- |
| 语音助手 | VAD → ASR → 意图识别 → TTS；再考虑回声消除与轮次判断 |
| 会议与访谈 | VAD → 说话人日志化 → ASR → 标点与摘要 |
| 噪声与多人对话 | 降噪 / 分离 → 重叠检测 → 说话人模块 → ASR |
| 副语言理解 | AED/SED、情绪识别、语气分类、时间定位 |
| 知识库问答 | Embedding → 召回 → Reranker → 抽取或专用小模型 |
| 文档处理 | OCR → 布局 → 表格 → 信息抽取与问答 |
| 设备监测 | 时序异常检测、声音事件检测、视觉缺陷检测 |

这是组件清单，不表示每个场景都应串联所有组件。先测单模块与端到端基线，再决定哪里值得改。

## 7. 后续怎样变成 ROI Goal？

现阶段只列方向，不启动任务。以后选定一个方向，再补齐：具体场景、模型起点、数据、主指标、冻结评测、不可退化项、预算和产物；按照 [Goal 纯文本模板](../RSI-Template/goal.zh.txt)形成可交给具体 Agent 的任务。

| 方向示例 | 可定义的任务目标 | 关键约束示例 |
| --- | --- | --- |
| ASR | 在指定语音分布下降低 WER/CER | 不能改评分口径或通过删除难样本刷分 |
| VAD | 在固定误报率下提高语音召回 | 不增加短词与句首句尾的截断 |
| AED | 提高长尾事件的宏平均 F1 或事件级检出 | 不用高频事件掩盖稀有事件退化 |
| TTS | 降低读错和漏读，提高独立听测表现 | 自然度、音色及真实听感不能只靠 ASR 代理分数代替 |
| Classifier | 改善宏平均 F1 与关键类别召回 | 监控校准和少数类别，不只看总体准确率 |
| Embedding / Reranker | 提高 Recall@K / nDCG@K | 固定候选库、相关性标签与检索预算 |

这些是目标形式示例，具体数值必须在看到真实基线后确定。任务模型变好与改进器自身进化是两个层面，分别保留证据。

## 8. 模型与资料入口

以下仅为查找具体模型的入口，本次没有下载权重或执行模型：

- [Hugging Face 任务总览](https://huggingface.co/tasks)
- [Whisper-small](https://huggingface.co/openai/whisper-small) / [Qwen3-ASR-0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B)
- [Silero VAD 原项目](https://github.com/snakers4/silero-vad) / [HF ONNX 转换版](https://huggingface.co/onnx-community/silero-vad)
- [pyannote 说话人日志化](https://huggingface.co/pyannote/speaker-diarization-community-1)
- [SpeechBrain 模型](https://huggingface.co/speechbrain) / [SUPERB 任务模型](https://huggingface.co/superb)
- [MMS-TTS 英文模型](https://huggingface.co/facebook/mms-tts-eng)
- [MiniLM 文本 Embedding](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) / [MiniLM Reranker](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2)
- [TrOCR-small](https://huggingface.co/microsoft/trocr-small-printed) / [SegFormer-B0](https://huggingface.co/nvidia/segformer-b0-finetuned-ade-512-512)
- [CLIP](https://huggingface.co/openai/clip-vit-base-patch32) / [BLIP-base](https://huggingface.co/Salesforce/blip-image-captioning-base)
- [Chronos-T5-tiny](https://huggingface.co/amazon/chronos-t5-tiny)

上述分类是实用导航，未穷尽所有任务，也不是 Hugging Face 的逐字官方分类。真正开展实验时，再核对具体模型的大小、许可、访问条件、数据语言与是否支持所需训练方式。

## 9. 现有设计与实验入口

本目录用于大模型驱动其他任务模型的迭代研发：从错误诊断、候选实验到训练、评测和有效版本继承。

当前内容：

- [ASR 链路设计](ASR/design.zh.md)：数据、伪标签、训练、独立评测及回滚。
- [实验组织说明](experiments/README.md)：未来实验的计划、账本、结果与版本谱系。

目前仅有设计资料，尚未运行验证实验。后续可按任务新增目录，例如说话人日志化；真实实验需先落实数据、许可、预算和冻结评测口径。

共享方法见 [RSI 研究资料](../RSI-Research/README.md)，任务指令见 [纯文本 Goal 模板](../RSI-Template/goal.zh.txt)。
