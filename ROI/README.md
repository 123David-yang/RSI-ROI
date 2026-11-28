# ROI：可以迭代改进的小模型与场景模型

本页是一份研究方向清单：梳理大模型可以帮助改进哪些小模型、领域模型和场景模型。参考 Hugging Face 的[任务分类](https://huggingface.co/tasks)与常见开源模型路线；不是模型排行榜，也不要求现在下载、训练或部署。

这里的“小模型”指适合在有限资源下开展实验的任务模型，不按同一个参数阈值定义所有领域。下列名字是模型家族或候选示例，具体型号、语言与大小在开展实验时再选。


### 如何读评测两列

- **↑ 越高越好，↓ 越低越好。** 每行最多列两个首选可计算指标，按具体子任务选择；不存在对所有场景都最优的统一指标。
- **†：候选语料，需要自己冻结留出集、补充/核对金标或定义评测任务；不是拿来即用的官方测试集。‡：从已有标签、条件或语料派生的评测入口。** 没有标记也仍需核对具体版本的 split、标签可用性和访问条件。
- 每行给出至少五项相关入口，但不把同一语料的版本、子集或噪声条件冒充独立数据集。强制对齐、AEC 等领域已在行内注明共享来源；这些行不能据此声称有五个独立原生测试集。
- 同一个数据集只能评估它确实提供标签的子任务；宽泛类型中的分类/回归、检测/识别、定位/片段分类分别计算，不把不同协议原始分数直接平均。官方隐藏标签可能需要提交评测服务器，也不等于标签可公开下载。
- 开发集用于选择配置，最终测试集隔离；固定划分、版本、归一化、评分实现与阈值。所有数据名称是选型入口，本次没有下载数据或运行模型。

## 1. 语音与音频

| 模型类型 | 做什么 | 常见模型或路线 | 主要可计算指标（最多两个） | 相关评测数据 / 测试入口（至少五项） |
| --- | --- | --- | --- | --- |
| **ASR：语音识别** | 语音转文字 | Whisper 小尺寸、Qwen3-ASR-0.6B、wav2vec 2.0、Conformer | WER ↓；CER ↓ | LibriSpeech；Common Voice；FLEURS；AISHELL-1；GigaSpeech |
| **TTS：语音合成** | 文字生成语音 | VITS、Piper、SpeechT5、MMS-TTS | 固定 ASR 的 CER ↓；说话人嵌入余弦相似度 ↑（均为代理） | LJSpeech†；VCTK†；LibriTTS；AISHELL-3；Hi-Fi TTS† |
| **VAD：语音活动检测** | 判断哪些时间段有人说话 | Silero VAD、小型卷积/循环网络 | 帧级 F1 ↑；漏检率 ↓（固定误报率） | AVA-Speech；DIHARD III‡；AMI‡；VoxConverse‡；AliMeeting‡ |
| **AED / SED：声音事件检测** | 检测咳嗽、笑声、门铃、警报等事件及时间位置 | PANNs、AST、CRNN；全片分类与时间定位需要区分 | 事件级 F1 ↑（SED）；mAP ↑（片段分类） | DESED；MAESTRO Real；TUT Sound Events 2017；AudioSet（分类/强标注子集）；FSD50K（分类） |
| **声学场景分类** | 判断办公室、街道、车内等环境 | 小型 CNN、音频 Transformer 分类器 | Accuracy ↑；Macro-F1 ↑ | TUT Acoustic Scenes 2017；TAU Urban Acoustic Scenes 2019；TAU Urban Acoustic Scenes 2020 Mobile；TAU Urban Acoustic Scenes 2022 Mobile；TAU Urban Acoustic Scenes 2024 Mobile（同系列不同版本） |
| **KWS：关键词 / 唤醒词检测** | 识别唤醒词和固定语音指令 | DS-CNN、TC-ResNet、Speech Commands 分类器 | 误触发次数/小时 ↓；漏检率 ↓（固定阈值） | Google Speech Commands；Multilingual Spoken Words Corpus；Hey Snips；Mobvoi Hotwords；Hey Snapdragon（分类集转连续唤醒需另设协议） |
| **LID：语言识别** | 判断音频使用什么语言 | ECAPA、MMS-LID | Accuracy ↑；Macro-F1 ↑ | VoxLingua107；FLEURS；Common Voice；MLS；NIST LRE（按可获得且获许可的版本） |
| **说话人验证 / 识别** | 判断是否同一说话人，或在指定身份集合中识别 | ECAPA-TDNN、x-vector | EER ↓；minDCF ↓（验证任务） | VoxCeleb1；SITW；CN-Celeb；VOiCES；SdSV Challenge 2020（按各自 trial 协议） |
| **说话人日志化** | 标出谁在什么时间说话 | pyannote、说话人嵌入与聚类；属于组合链路 | DER ↓；JER ↓ | AMI；DIHARD III；VoxConverse；AliMeeting；AISHELL-4 |
| **说话人变化检测** | 找到说话人切换位置 | 时序分类器、说话人嵌入差异检测 | 边界 F1 ↑；边界时间 MAE ↓ | AMI‡；DIHARD III‡；VoxConverse‡；AliMeeting‡；AISHELL-4‡（由说话人区间派生） |
| **重叠语音检测** | 判断是否有多人同时说话 | 语音分段模型、时序分类器 | 帧级 F1 ↑；AUPRC ↑ | AMI‡；DIHARD III‡；VoxConverse‡；AliMeeting‡；AISHELL-4‡（由重叠区间派生） |
| **SER：语音情绪识别** | 识别情绪或情感维度 | HuBERT / wav2vec 2.0 加分类头 | UAR ↑；Macro-F1 ↑（分类设定） | IEMOCAP；MSP-Podcast；CREMA-D；RAVDESS；MELD（标签与说话人划分分别冻结） |
| **副语言识别** | 识别笑、哭、叹气、语气及其他发声方式 | 音频编码器加多标签或时序分类头 | Macro-F1 ↑；mAP ↑（多标签设定） | VocalSound；NonSpeech7k；AudioSet 人声事件子集；ComParE 2013 Social Signals；ExVo（情感/发声子任务不同） |
| **语音增强 / 降噪** | 降低噪声、提高语音清晰度 | RNNoise、DeepFilterNet、MetricGAN+ | SI-SDR ↑；STOI ↑（有干净参考） | VoiceBank+DEMAND；DNS Challenge 合成测试集；CHiME-3（配对模拟部分）；REVERB Challenge（模拟部分）；WHAM!（配对降噪设定） |
| **语音分离** | 从混合录音中拆分不同说话人 | Conv-TasNet、SepFormer | SI-SDRi ↑；SDRi ↑（固定实现） | WSJ0-2mix；WSJ0-3mix；LibriMix；WHAM!；WHAMR!（WSJ 系列共享底层语料） |
| **AEC：声学回声消除** | 抑制扬声器回声，保留近端人声 | 传统自适应滤波与小型神经回声消除模型 | ERLE ↑（远端单讲）；近端 SI-SDR ↑（有参考双讲） | AEC Challenge ICASSP 2021；AEC Challenge ICASSP 2022；AEC Challenge ICASSP 2023；2023 远端单讲子集‡；2023 双讲子集‡（后两项为同源子集） |
| **强制对齐 / 时间戳模型** | 给已知转录分配词或音素时间位置 | CTC 对齐、MFA、Qwen3 ForcedAligner | 边界 MAE ↓；边界命中率@容差 ↑ | TIMIT；Buckeye；FA-Bench clean‡；FA-Bench noise‡；FA-Bench reverb‡（仅两类底层人工语料，不是五个独立来源） |
| **标点与断句恢复** | 给 ASR 文本恢复标点和句界 | 小型 BERT / Transformer 序列标注器 | 标点 Macro-F1 ↑；句界 F1 ↑ | IWSLT 2011 标点恢复；TED2020‡；Europarl‡；SEAME†；AMI†（后四项需派生规则或金标核对） |
| **语音质量评价** | 自动估计噪声、失真或主观听感 | DNSMOS、NISQA 等质量估计器 | SRCC ↑；RMSE ↓（对人工 MOS 标签） | BVCC；SOMOS；NISQA Corpus；PSTN Corpus；TCD-VoIP（按失真类型和评分尺度分别评估） |
| **神经声码器** | 将声学表示转换成波形 | HiFi-GAN、轻量 Vocos 等路线 | 多分辨率 STFT loss ↓；LSD ↓（配对重建） | LJSpeech†；VCTK†；LibriTTS；AISHELL-3；Hi-Fi TTS†（冻结前端与留出说话人） |

可研究的切入口：口音与噪声适配、边界漏检、长停顿误触发、稀有声音、多人混说、伪标签清洗、小样本训练、蒸馏、量化以及链路组合。说话人相关任务可优先使用授权数据和匿名说话人编号。

## 2. 文本、语言与检索

| 模型类型 | 做什么 | 常见模型或路线 | 主要可计算指标（最多两个） | 相关评测数据 / 测试入口（至少五项） |
| --- | --- | --- | --- | --- |
| **通用文本 classifier** | 内容、主题、类别判定 | DistilBERT、MiniLM、轻量中文编码器 | Macro-F1 ↑；Accuracy ↑ | AG News；DBpedia-14；TREC-6；THUCNews†；20 Newsgroups |
| **情感分类** | 正负面、情绪与态度判断 | 编码器分类头 | Macro-F1 ↑；Accuracy ↑ | SST-2；IMDb；Yelp Polarity；Amazon Polarity；ChnSentiCorp |
| **意图识别 / 路由** | 判断用户意图并选择对应工具或业务流程 | 小型分类器、句向量加分类头 | Macro-F1 ↑；Accuracy ↑ | CLINC150；BANKING77；SNIPS；ATIS；MASSIVE（固定标签空间与未知意图规则） |
| **NER：实体识别** | 提取人名、地点、机构和领域术语 | BERT-CRF、token classifier | 实体级 Micro-F1 ↑；实体级 Macro-F1 ↑ | CoNLL-2003；OntoNotes 5.0；WNUT-17；MSRA NER；CLUENER2020 |
| **信息抽取** | 提取关系、事件与结构化字段 | 序列标注器、小型文本生成模型 | 结构化抽取 Micro-F1 ↑；字段 EM ↑ | TACRED；FewRel；DocRED；ACE 2005；SciERC（关系/事件任务分别计算） |
| **Embedding：文本向量** | 语义相似度、聚类和召回 | MiniLM、E5、BGE 的小尺寸版本 | nDCG@10 ↑；Recall@100 ↑（检索设定） | BEIR SciFact；BEIR NFCorpus；BEIR FiQA；BEIR TREC-COVID；MS MARCO（使用可评分的 dev/test） |
| **Reranker：重排** | 对检索候选再次排序 | MiniLM cross-encoder、小尺寸 BGE reranker | nDCG@10 ↑；MRR@10 ↑ | MS MARCO dev；TREC DL 2019；TREC DL 2020；BEIR SciFact；BEIR NFCorpus（固定首阶段候选池） |
| **稀疏检索模型** | 生成用于词项检索的表示 | SPLADE 等学习式稀疏检索 | nDCG@10 ↑；Recall@100 ↑ | BEIR SciFact；BEIR NFCorpus；BEIR FiQA；BEIR TREC-COVID；MS MARCO（固定分词与索引） |
| **抽取式问答** | 从给定材料中定位答案 | MiniLM / DistilBERT QA | EM ↑；Token-F1 ↑ | SQuAD 1.1；SQuAD 2.0；NewsQA；Natural Questions 短答案；CMRC2018（转换与多答案协议冻结） |
| **文本摘要** | 压缩长文本并保留关键信息 | 小尺寸 T5、领域摘要模型 | ROUGE-L ↑；BERTScore-F1 ↑（代理） | CNN/DailyMail；XSum；SAMSum；Multi-News；LCSTS†（中文分词和测试划分固定） |
| **机器翻译** | 将一种语言转换为另一种 | OPUS-MT / Marian、较小的多语言模型 | chrF++ ↑；SacreBLEU ↑ | WMT14；WMT16；WMT19；FLORES-200 devtest；IWSLT 2017（版本与语言对分别固定） |
| **纠错与规范化** | 修正拼写、转写错误，规范数字或术语 | 序列标注、小型 encoder-decoder、规则与模型组合 | 纠错 F0.5 ↑；句级 EM ↑ | CoNLL-2014；BEA-2019；JFLEG；FCE；SIGHAN 2015（语法纠错/拼写子任务分别报告） |
| **内容审核 classifier** | 识别垃圾内容、不当内容或业务违规 | 专用小型分类器 | Macro-F1 ↑；AUPRC ↑ | Jigsaw Toxic Comment；Civil Comments；HateXplain；OLID；SMS Spam Collection（不同审核定义不可直接合并） |
| **专用小语言模型** | 在限定领域生成、调用工具或输出结构化结果 | Qwen3-0.6B、SmolLM、其他小尺寸开放模型 | 任务准确率 ↑（含 EM 设定）；pass@1 ↑（代码子任务） | MMLU；ARC-Challenge；GSM8K；HumanEval；MBPP（按子任务原生评分，不计算混合总分） |

可研究的切入口：领域难负例、类别不均衡、标签噪声、意图混淆、召回与排序错位、拒答校准、教师蒸馏，以及减少事实性错误。Embedding 和 reranker 的训练与评估应区分召回和排序职责。

## 3. 图像、视觉与文档

| 模型类型 | 做什么 | 常见模型或路线 | 主要可计算指标（最多两个） | 相关评测数据 / 测试入口（至少五项） |
| --- | --- | --- | --- | --- |
| **图像 classifier** | 判断图像类别或质量 | MobileNet、EfficientNet、轻量 ViT | Top-1 Accuracy ↑；Macro-F1 ↑ | ImageNet-1k；CIFAR-10；CIFAR-100；Oxford-IIIT Pet；Flowers102 |
| **目标检测** | 找出物体位置和类别 | YOLO 小尺寸、DETR 小型变体 | COCO mAP ↑；AP50 ↑ | COCO；Pascal VOC；Objects365；Open Images；VisDrone（忽略区域与类别映射固定） |
| **语义分割** | 给每个像素标类别 | SegFormer-B0、轻量 U-Net | mIoU ↑；mAcc ↑ | ADE20K；Cityscapes；Pascal VOC 2012 segmentation；COCO-Stuff；CamVid |
| **实例分割** | 区分同类物体的不同实例 | 小型实例分割网络 | Mask mAP ↑；Mask AP50 ↑ | COCO instance；LVIS；Cityscapes instance；Pascal VOC/SBD instance；BDD100K instance（标签与IoU协议固定） |
| **OCR：文字识别** | 图像中的文字转成文本 | PP-OCR、TrOCR-small | CER ↓；WER ↓（文字识别子任务） | ICDAR 2013 recognition；ICDAR 2015 recognition；IIIT5K；SVT；IAM（检测裁剪/词与行级分别报告） |
| **文档布局分析** | 检测标题、段落、表格和阅读顺序 | 布局检测模型、LayoutLM 系列组件 | 布局 mAP ↑；类别 Macro-F1 ↑ | DocLayNet；PubLayNet；DocBank；M6Doc；D4LA（部分类别或标注形式需转换‡） |
| **表格结构识别** | 恢复行列、单元格和合并关系 | 专用表格检测与结构模型 | TEDS ↑；GriTS ↑（需可对应的结构金标） | PubTabNet；PubTables-1M；FinTabNet；SciTSR；ICDAR 2013 table（各自结构表示需适配‡） |
| **姿态 / 关键点估计** | 定位人体或物体关键点 | 轻量姿态网络、关键点检测器 | PCK ↑；OKS-mAP ↑（对应标注适用时） | COCO Keypoints；MPII；CrowdPose；PoseTrack；Halpe（关键点定义与协议分别固定） |
| **深度估计** | 从图像估计场景深度 | Depth Anything 小尺寸 | AbsRel ↓；RMSE ↓ | NYU Depth V2；KITTI Depth；DIODE；ETH3D；ScanNet（深度尺度及有效区域分别冻结） |
| **目标跟踪** | 在视频中持续追踪物体 | 检测器与 ByteTrack 等跟踪算法组合 | HOTA ↑；IDF1 ↑ | MOT17；MOT20；DanceTrack；SportsMOT；KITTI Tracking |
| **工业缺陷 / 视觉异常检测** | 找出少见缺陷和异常区域 | 小型视觉编码器、PatchCore 等特征方法 | 图像级 AUROC ↑；像素级 AUROC ↑ | MVTec AD；MVTec LOCO AD；VisA；BTAD；MPDD（需要定位标注的部分才计算像素指标） |
| **图像超分 / 去噪 / 修复** | 提升清晰度或修复退化图像 | 小型超分网络、U-Net、轻量恢复网络 | PSNR ↑；SSIM ↑ | Set5（超分）；Set14（超分）；SIDD（去噪）；DND（去噪）；GoPro（去模糊）（子任务分别评估） |
| **视频动作识别** | 识别视频中的动作或活动 | 小型时空网络、视频分类器 | Top-1 Accuracy ↑；Macro-F1 ↑ | UCF101；HMDB51；Kinetics-400；Something-Something V2；Diving48 |

可研究的切入口：特定设备和光照、低清晰度、长尾类别、漏检和误检、合成缺陷、主动标注及模型压缩。算法型组件可以作为可优化链路的一部分，不能都直接称为可微调神经模型。

## 4. 多模态与跨模态

| 模型类型 | 做什么 | 常见模型或路线 | 主要可计算指标（最多两个） | 相关评测数据 / 测试入口（至少五项） |
| --- | --- | --- | --- | --- |
| **图文 Embedding** | 文字检索图片、图片检索文字 | CLIP、SigLIP 的较小版本 | Recall@1 ↑；Recall@10 ↑ | Flickr8k；Flickr30k；COCO Captions；Multi30K；XM3600（检索方向与候选池固定） |
| **图像描述** | 为图像生成说明 | BLIP-base、小型图文生成模型 | CIDEr ↑；SPICE ↑（有参考描述） | COCO Captions；Flickr8k；Flickr30k；nocaps；TextCaps |
| **视觉问答** | 结合图像回答问题 | 小型 VLM、编码器与问答头 | 官方 VQA Accuracy ↑；EM ↑（适用时） | VQAv2；GQA；OK-VQA；A-OKVQA；TextVQA（按各自答案规范计算） |
| **文档问答** | 根据文档图像和文字回答问题 | OCR + 检索 + 小模型，或专用文档模型 | ANLS ↑；EM ↑（适用时） | DocVQA；InfographicVQA；MP-DocVQA；DUDE；ChartQA（数值宽容与ANLS适用范围依官方协议） |
| **音文 Embedding** | 用文本检索声音或进行音文匹配 | CLAP 等音文对比学习路线 | Recall@1 ↑；Recall@10 ↑ | AudioCaps；Clotho；MACS†；MusicCaps†；WavCaps†（后三项需定义留出检索集，WavCaps并非原生标准测试集） |
| **音视频事件识别** | 结合画面与声音判断事件 | 音视频编码器与融合分类头 | 事件 F1 ↑；分类 Accuracy ↑（对应子任务） | AVE；LLP；VGGSound；MUSIC；EPIC-SOUNDS（时间定位/分类标注范围不同） |

可研究的切入口：领域对齐、难负例、模态缺失、图文不一致、检索质量以及限制生成幻觉。多组件系统需要明确各组件与总资源的预算。

## 5. 时序、表格、推荐与预测

| 模型类型 | 做什么 | 常见模型或路线 | 主要可计算指标（最多两个） | 相关评测数据 / 测试入口（至少五项） |
| --- | --- | --- | --- | --- |
| **时间序列预测** | 预测销量、流量、能耗等未来数值 | Chronos-T5-tiny、小型 PatchTST、传统统计基线 | MAE ↓；RMSE ↓ | ETTh1；ETTm1；Electricity；Traffic；Weather（滚动窗口与预测长度固定） |
| **时序异常检测** | 检测设备或业务指标异常 | 自编码器、小型时序网络、统计方法 | 事件级 F1 ↑；AUPRC ↑ | SMD；SMAP；MSL；SWaT；PSM（不使用会夸大结果的无说明 point-adjustment） |
| **时序分类 / 事件检测** | 判断传感器片段所属状态或事件 | 1D CNN、TCN、小型 Transformer | Macro-F1 ↑；Accuracy ↑ | UCR ECG200；UCR FordA；UCR ElectricDevices；UEA BasicMotions；UEA UWaveGestureLibrary（类别/事件标注范围分别确认） |
| **表格分类 / 回归** | 根据结构化特征分类或预测数值 | LightGBM、XGBoost、小型 MLP、表格专用模型 | Macro-F1 ↑（分类）；RMSE ↓（回归） | UCI Adult；UCI Bank Marketing；HIGGS；California Housing；UCI Abalone（不同子任务分别报告） |
| **推荐召回 / 排序** | 匹配用户与物品，排序候选 | 双塔、小型排序网络、树模型 | Recall@20 ↑；nDCG@20 ↑ | MovieLens-1M；Amazon Reviews recommendation splits†；Yelp recommendation splits†；Gowalla；Last.fm（时间/用户划分与负例协议固定） |
| **图模型** | 节点分类、连接预测和关系建模 | GCN、GraphSAGE、小型 GNN | Accuracy ↑；Macro-F1 ↑（节点分类） | Cora；CiteSeer；PubMed；ogbn-arxiv；ogbn-products（链路预测另设原生指标，不混算） |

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


## 10. 指标与数据使用要点

### 语音与音频

- WER/CER 使用全语料累计编辑计数；VAD 固定采样步长与误报操作点。DER/JER 固定 collar、重叠计分和非语音区域规则。
- KWS 的误触发/小时需要连续音频；孤立词分类测试集只能先测其分类子任务，不能直接冒充连续唤醒性能。
- 边界 MAE、命中率、PCK、事件 F1 都必须预先定义容差和匹配规则。普通 ASR 转录或自动对齐不等于人工时间边界真值。
- TTS 的固定 ASR 错误率与说话人相似度只是可计算代理，不等于自然度或真实听感；声码器的谱损失同样不能单独证明听起来更好。语音质量预测模型的 SRCC/RMSE 要对照独立人工 MOS 标签，不能拿另一个预测器的分数充当真值。
- ERLE 只在适当的远端单讲区间解释；双讲时还要评估近端保真。SI-SDR、STOI 等有参考指标只对确有配对干净参考的测试部分适用。

### 文本、视觉与结构化任务

- 检索固定语料库、相关性标签、K 和候选生成方式。文本向量也可以做相似度或聚类，但本表选择检索这一明确子任务，不以检索分数代表全部能力。
- 摘要、翻译和描述指标依赖参考文本与实现；分数提高不能独立证明事实正确。小语言模型的代码 pass@1 使用隔离的执行环境，其他任务使用其原生准确率/EM。
- 检测/分割冻结 IoU、类别与忽略区间；PSNR/SSIM 固定颜色空间、尺度及边缘裁切。表格 TEDS/GriTS 需要对应格式或明确转换，不能直接跨标注格式比较。
- 时间序列按时间划分，推荐任务固定候选与负采样；图任务区分节点、边与图级预测。广义类型没有一份通吃所有子任务的测试集。

### 数据与评测的一手入口

- 语音多任务：[SUPERB](https://superbbenchmark.org/)；语音语料：[OpenSLR](https://www.openslr.org/)。
- 声音事件：[AudioSet](https://research.google.com/audioset/)；[DCASE](https://dcase.community/)；[DESED](https://github.com/turpaultn/DESED)。
- 会议语音：[AMI](https://groups.inf.ed.ac.uk/ami/corpus/)；[DIHARD](https://dihardchallenge.github.io/)；[VoxConverse](https://github.com/joonson/voxconverse)。
- 降噪与回声：[DNS Challenge](https://github.com/microsoft/DNS-Challenge)；[AEC Challenge](https://github.com/microsoft/AEC-Challenge)。
- 对齐：[MFA 对齐评价说明](https://github.com/MontrealCorpusTools/Montreal-Forced-Aligner/blob/main/docs/source/user_guide/implementations/alignment_evaluation.md)；[FA-Bench](https://github.com/olewave/fa-bench)。
- 语音质量：[NISQA](https://github.com/gabrielmittag/NISQA)；[MOS-Bench](https://wenchinhuang.com/sheet/mos-bench/)。
- 文本检索：[BEIR 数据列表](https://github.com/beir-cellar/beir)；[MTEB](https://github.com/embeddings-benchmark/mteb)。
- NLP 数据与评测：[GLUE](https://gluebenchmark.com/)；[SQuAD](https://rajpurkar.github.io/SQuAD-explorer/)；[SacreBLEU](https://github.com/mjpost/sacrebleu)。
- 通用数据导航：[Hugging Face Datasets](https://huggingface.co/datasets)；[TensorFlow Datasets](https://www.tensorflow.org/datasets/catalog/overview)。
- 视觉：[COCO](https://cocodataset.org/)；[MOTChallenge](https://motchallenge.net/)；[DocLayNet](https://github.com/DS4SD/DocLayNet)。
- 文档结构：[PubTables-1M / GriTS](https://github.com/microsoft/table-transformer)；[DocVQA](https://www.docvqa.org/)。
- 音文数据：[AudioCaps](https://audiocaps.github.io/)；[Clotho](https://github.com/audio-captioning/clotho-dataset)。
- 时序：[UCR/UEA](https://www.timeseriesclassification.com/)；[Monash Forecasting Archive](https://forecastingdata.org/)；[OmniAnomaly/SMD](https://github.com/NetManAIOps/OmniAnomaly)。
- 表格、推荐、图：[UCI](https://archive.ics.uci.edu/)；[MovieLens](https://grouplens.org/datasets/movielens/)；[Open Graph Benchmark](https://ogb.stanford.edu/docs/dataset_overview/)。

清单核对日期：2026-11-28。数据许可、授权、下载地址和可用 split 需在选定具体实验后再核验；列入目录不代表已下载、已获全部使用权限或已经跑通。
