王若冰 / Ruobing Wang

UNSW 人工智能硕士在读，本科吉林大学软件工程。
平时主要在做大模型应用和计算机视觉相关的东西，下面几个是最近折腾的项目。

**rag_project** — 一个课程资料的 RAG 问答系统。
拿 UNSW 的课件做的，PDF 解析后建向量库，针对中文提问英文资料的情况加了查询改写和多查询检索，回答会带引用来源。

**resume_qlora** — 用 QLoRA 微调小模型做中文简历结构化抽取。
8GB 显卡上微调 Qwen2.5-1.5B，把简历文本转成结构化 JSON，顺手做了个岗位匹配打分。

**plate_recognition** — 车牌识别。
YOLOv8-pose 检角点做透视矫正，再用 CRNN + CTC 直接识别整串，不做字符分割。

联系：lxl2447egret@163.com
