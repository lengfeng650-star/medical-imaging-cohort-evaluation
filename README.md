---
pretty_name: 医学影像多模态模型评测集（队列影像评测）
license: other
license_name: source-specific
license_link: https://github.com/lengfeng650-star/medical-imaging-cohort-evaluation/blob/main/meta/SHP_%E5%BD%B1%E5%83%8F%E6%9D%A5%E6%BA%90%E4%B8%8E%E7%BD%B2%E5%90%8D_2026-12-29.md
language:
- zh
tags:
- 医学影像
- 队列影像
- 纵向影像
- 多时点评测
- 随访决策
- 视觉问答
- clinical-benchmark
task_categories:
- visual-question-answering
size_categories:
- n<1K
configs:
- config_name: serial-imaging
  data_files:
  - split: test
    path: data/serial-imaging/SHP_多时点影像对照判读_2026-12-29.jsonl
- config_name: follow-up-decision
  data_files:
  - split: test
    path: data/follow-up-decision/SHP_随访评估与诊疗决策_2026-12-29.jsonl
---

# 医学影像多模态模型评测集（队列影像评测）

40 例、40 题、120 张图。每题对应同一病例按时间排列的三次检查，附参考答案和解析。

[下载完整数据集 ZIP（GitHub）](https://github.com/lengfeng650-star/medical-imaging-cohort-evaluation/archive/refs/heads/main.zip)

## 数据构成

| 子集 | 题数 | 影像 |
| --- | ---: | ---: |
| [多时点影像对照判读](https://github.com/lengfeng650-star/medical-imaging-cohort-evaluation/blob/main/data/serial-imaging/SHP_%E5%A4%9A%E6%97%B6%E7%82%B9%E5%BD%B1%E5%83%8F%E5%AF%B9%E7%85%A7%E5%88%A4%E8%AF%BB%E8%AF%B4%E6%98%8E_2026-12-29.md) | 20 | 60 |
| [随访评估与诊疗决策](https://github.com/lengfeng650-star/medical-imaging-cohort-evaluation/blob/main/data/follow-up-decision/SHP_%E9%9A%8F%E8%AE%BF%E8%AF%84%E4%BC%B0%E4%B8%8E%E8%AF%8A%E7%96%97%E5%86%B3%E7%AD%96%E8%AF%B4%E6%98%8E_2026-12-29.md) | 20 | 60 |

两套均提供 Excel、JSONL 和配图。影像来自公开的去标识化检查，部分病史、检验结果和干预经过为教学情境。

## 字段清单

| 对象 | 字段 |
| --- | --- |
| JSONL 题目 | `id`、`department`、`modality`、`question`、`images`、`answer`、`explanation` |
| Excel 题表 | `题量序号`、`数据集名称`、`子分类`、`整合版`、`question（包含题干和提问）`、`answer（答案）`、`explanation（解析）`、`图片路径及图片文件名` |

## 适用场景

纵向对照阅片、影像变化判断和随访决策评测。

## 许可与署名

原创题目、参考答案、解析和说明采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。影像及原始研究数据依各来源许可。[影像来源与署名](https://github.com/lengfeng650-star/medical-imaging-cohort-evaluation/blob/main/meta/SHP_%E5%BD%B1%E5%83%8F%E6%9D%A5%E6%BA%90%E4%B8%8E%E7%BD%B2%E5%90%8D_2026-12-29.md)

## 联系方式

[数巨有谱官网](https://www.shujuyoupu.com/) · [bussiness@shujuyoupu.com](mailto:bussiness@shujuyoupu.com)
