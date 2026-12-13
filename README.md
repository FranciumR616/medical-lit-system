# 医学文献智能摘要与检索系统

<p>
<a href="https://github.com/FranciumR616/medical-lit-system/releases/latest"><img src="https://img.shields.io/github/v/release/FranciumR616/medical-lit-system?label=version&color=2563eb" alt="version"></a>
<a href="LICENSE"><img src="https://img.shields.io/github/license/FranciumR616/medical-lit-system?color=2ea44f" alt="license"></a>
<img src="https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white" alt="python">
<img src="https://img.shields.io/github/stars/FranciumR616/medical-lit-system?color=f0b400" alt="stars">
</p>

[在线使用](https://medical-lit-system-fy.streamlit.app/)　·　[Windows 桌面版](https://github.com/FranciumR616/medical-lit-system/releases/latest)　·　[产品落地页](https://fy66666-fy.github.io/medical-lit-system/)

<p align="center">
  <img src="docs/shots/01_home.jpg" width="800" alt="检索界面">
</p>

## 功能

输入关键词检索 PubMed，抓开放全文，生成中英对照摘要。摘要句子可以点回原文，标出所在章节和句序。P 值、95%CI、HR / OR / RR、样本量、均值±SD 会定位到原句上。

多篇文献能并排成对比表，研究设计、样本量、人群、终点、效应量、结论逐格填好，每格附原文片段；结论方向不一致时提示核对。摘要、对比表、证据等级、偏倚提示、PRISMA 筛选记录、引用导出都由本地规则引擎算，不调用大模型。结构化总结和综述的「结果概述 / 讨论」需要自己配 Key。

全文依次试 PMC 开放存档、Unpaywall 开放副本、无头浏览器抓发布商页面，抓不到就回落到摘要并在对比表里标注。本地 PDF 也能拖进来，分栏、章节、表格解析后和 PubMed 文献同构。单篇限 20 MB / 200 页。扫描件缺文本层，会提示先 OCR。

证据评价按研究设计给对应的信号问题清单（RoB 2 / NOS / AMSTAR-2 / AGREE II / SANRA / CARE / SYRCLE），题目做了简化，正式评价请用原版量表。引用导出六种：BibTeX / RIS / EndNote / MEDLINE / Vancouver / GB/T 7714。收藏可以分组、打标签、写笔记。

PDF 解析用 pdfplumber，不用 PyMuPDF。后者快一些，但 AGPL-3.0 许可会传染整个项目。

## MeSH 映射的坑

PubMed 有自动词表映射：输入 `lung cancer` 会找到 MeSH 主题词 `Lung Neoplasms`，把该词下的文献一起召回。映射只在精确匹配时生效。检索式里出现字段限定（`aspirin[tiab]`）或用引号扩住短语，映射会被整个绕过，界面没有提示，同义词就丢了。

看结果页折叠区里的「实际执行的检索式」能发现这件事。原样回显说明映射没生效，把同义词显式 OR 回去：

```
("Lung Neoplasms"[MeSH Terms] OR "Lung Cancer"[tiab] OR "Cancer of the Lung"[tiab]) AND ...
```

工具内可查 NLM 官方 MeSH 词表，拿主题词和入口词一键 OR 进检索式。它只查表、取词、拼接，不改动检索式里已有的内容。

## 运行

Python 3.10+。

```bash
pip install -r requirements.txt
streamlit run app.py
```

Windows 双击 `一键启动.bat`，`一键停止.bat` 关服务。Linux / macOS / WSL 用 `./setup.sh` 建环境，`./start.sh` 启动，`./stop.sh` 关闭。

Windows 桌面版用 PyInstaller 打包，免安装，当前 v4.0.0，产物在 `dist_v24/医学文献智能摘要/`。`_verify_exe.py` 会让 exe 以 `selftest` 模式真解析一份 PDF 并渲染首页，检查 CMap 数据和 `pdfium.dll` 在冻结环境里能加载。

## 配置

可选，不配也能用。写在 `.streamlit/secrets.toml` 或 Streamlit Cloud 的 Secrets 里：

```toml
TENCENT_SECRET_ID = "..."
TENCENT_SECRET_KEY = "..."
NCBI_API_KEY = "..."
```

结构化总结和综述的「结果概述 / 讨论」需要 Key，其余功能离线运行。密钥只存进程内存。

## 数据与隐私

不收集姓名、手机号、邮箱、身份证，不做行为追踪，不接广告与统计 SDK。检索历史和收藏存在本机 `data/`，云端按浏览器会话隔离。上传的 PDF 只在内存里解析，不写磁盘。密钥只存进程内存。

在线版刷新页面会换数据目录，收藏和历史会消失。侧边栏的「跨刷新保留」可以避开这一点，它会在网址里加一个匿名会话号 `?sid=…`，不含身份信息；带这个参数的网址不要分享给别人。默认关闭。

翻译经过第三方（腾讯云或自己配的模型），别在检索框里粘含患者身份信息的文本。上传 PDF 前确认有合法访问权。

## 许可

MIT，Copyright (c) 2026 fangyuan。

摘要、综述初稿、证据评价由算法生成，可能遗漏或过时，仅供文献调研参考，不构成诊疗建议。正式使用前核对 PubMed 原文。
