<!-- image -->

## Docs2KG: A Human-LLM Collaborative Approach to Unified Knowledge Graph Construction from Heterogeneous Documents

Qiang Sun The University of Western Australia Perth, WA, Australia pascal.sun@research.uwa.edu.au

## Sirui Li

Yuanyi Luo Harbin Institute of Technology Harbin, China luoyy@stu.hit.edu.cn

## Jichunyang Li

The University of Western Australia Perth, WA, Australia sirui.li@uwa.edu.au

The University of Western Australia Perth, WA, Australia jichunyang.li@uwa.edu.au

## Xiangrui Kong

The University of Western Australia Perth, WA, Australia xiangrui.kong@research.uwa.edu.au

Wenxiao Zhang The University of Western Australia Perth, WA, Australia wenxiao.zhang@research.uwa.edu.au

## Kai Niu

The University of Western Australia Perth, WA, Australia kai.niu@research.uwa.edu.au

## Wei Liu

The University of Western Australia Perth, WA, Australia wei.liu@uwa.edu.au

## Keywords

Unstructured Data;Heterogeneous Data;Knowledge Graph

## ACMReference Format:

Qiang Sun, Yuanyi Luo, Wenxiao Zhang, Sirui Li, Jichunyang Li, Kai Niu, Xiangrui Kong, and Wei Liu. 2025. Docs2KG: A Human-LLM Collaborative Approach to Unified Knowledge Graph Construction from Heterogeneous Documents. In Companion Proceedings of the ACM Web Conference 2025 (WWWCompanion '25), April 28-May 2, 2025, Sydney, NSW, Australia. ACM, New York, NY, USA, 4 pages. https://doi.org/10.1145/3701716.3715309

## 1 Introduction

Document-centric knowledge management faces significant challenges as unstructured documents proliferate across enterprises in various formats (e.g., words, web pages, PDFs) and modalities (e.g., text, tables, images), with these heterogeneous sources accounting for over 80% of corporate data lakes [7]. The absence of standardized structure in these documents, coupled with the diverse formats and implicit semantic relationships among modalities, makes it particularly challenging to extract, integrate, and utilize the valuable knowledge embedded within them for downstream applications.

While Large Language Models (LLMs) demonstrate remarkable capabilities in natural language understanding and generation, they face critical challenges in enterprise applications due to hallucination and the inability to effectively ground responses in source documents. Knowledge graphs address these limitations by providing a structured representation that explicitly captures semantic relationships and maintains document provenance, enabling reliable fact verification and context-aware reasoning through Retrieval Augmented Generation (RAG) [4]. This necessitates the development of a robust documents-to-knowledge-graph pipeline that can effectively process heterogeneous documents and construct comprehensive knowledge representations.

The aimed pipeline typically comprises two critical stages: document digitization and knowledge graph construction. Although document digitization-particularly for scanned PDFs-has historically been challenging, requiring sophisticated layout analysis

## Abstract

Enterprises generate vast amounts of unstructured documents, posing challenges for knowledge extraction and representation. Large language models (LLMs) offer strong potential for processing such data but struggle with factual accuracy and provenance. Knowledge graphs (KGs) provide a structured framework to address these limitations [6], yet constructing high-quality KGs from heterogeneous data remains a challenge. To address this issue, we present Docs2KG , a modular framework to build high-quality KGs from diverse unstructured documents. We first employs state-of-the-art document processing techniques to extract textual content, tabular data, and figures. The extracted information is then unified into a multifaceted KG with three aspects: (1) a Layout KG capturing document structural hierarchies, (2) a Metadata KG preserving document properties, and (3) a Semantic KG representing domain-specific entities and relationships. Docs2KG supports multiple construction paradigms for Semantic KG: ontology-based approaches, hybrid NLP pipelines with LLM verification, LLM-guided ontology generation, and specialized models for named entity recognition, event extraction, and causal relationship identification to enhance semantic coverage and accuracy. A key feature of Docs2KG is its human-in-the-loop verification interface, enabling iterative quality assessment and refinement of the resulting KGs. Docs2KG is openly available at https://docs2kg.ai4wa.com, with the aim of advancing knowledge graph construction research and accelerating enterprise applications through high-quality knowledge graph construction.

## CCS Concepts

- Computing methodologies → Semantic networks .

<!-- image -->

This work is licensed under a Creative Commons Attribution 4.0 International License. WWWCompanion '25, Sydney, NSW, Australia

© 2025 Copyright held by the owner/author(s). ACM ISBN 979-8-4007-1331-6/25/04 https://doi.org/10.1145/3701716.3715309

Figure 1: Docs2KG Framework Design: Multifaceted Knowledge Graph (MetadataKG, LayoutKG, SemanticKG) Construction followed by Human-in-the-loop Quality Assurance. SemanticKG adopts an extensible, modular pipeline design.

<!-- image -->

and OCR techniques, recent advancements in this area have significantly improved extraction accuracy for both text and rich elements like tables and figures. However, the knowledge graph construction stage remains a significant bottleneck. Traditional approaches require extensive manual annotation (bottom-up) or subject domain expertises (SMEs) for ontology construction (top-down), making full automation impractical. Although recent attempts leverage LLMs for automated knowledge graph construction, they face limitations in output quality and domain generalizability, particularly in specialized fields. The integration of these two stages into a robust, end-to-end pipeline thus presents unique challenges, primarily stemming from the knowledge graph construction phase rather than document digitization at the current stage.

In this work, we present a modularized pipeline for knowledge graph construction from unstructured documents. The pipeline first utilizes existing document digitization technologies (e.g., Docling [7]) to extract text, tables, and figures. These extracted elements are then processed through our knowledge graph construction framework, which builds knowledge graphs comprising three aspects: Layout KG, Metadata KG, and Semantic KG. While Layout and Metadata KGs follow well-defined construction rules, the Semantic KG construction adapts to different scenarios: (1) for domains with established ontology, we employ ontology-based construction with LLM prompting, (2) for scenarios with predefined entity or relation lists, we implement traditional NLP-based extraction with LLM verification, and (3) for cases without prior knowledge structures, we use LLM to generate an initial domain ontology based on domain descriptions. For domain-specific applications, ontology and entity lists can be bootstrapped from public annotation datasets. The framework also supports the integration of specialized models for named entity recognition, event extraction, and causal relation extraction. Finally, the constructed knowledge graphs undergo human verification through an annotation interface, enabling quality assurance and model improvement.

## 2 Related Work

Document Digitization Previous work in document digitization can be broadly categorized into two streams based on input formats. The first stream addresses native digital documents (e.g., web pages, office documents, emails, generated PDFs) that are inherently machine-readable and can be processed using conventional parsing techniques [7]. The second stream addresses scanned PDF documents, which present unique challenges due to their imagebased nature, necessitating sophisticated pipelines for document understanding that incorporate layout analysis, optical character recognition (OCR), table recognition, etc.

Retrieving private knowledge from unstructured documents to augment LLMs is gaining traction. Recent advances in scanned PDF digitization address key challenges, with systems like IBM's Docling [7] and Shanghai AI Lab's MinerU [8] leveraging dual-path architectures for efficient processing of both machine-readable and scanned documents. The widespread adoption of these systems is evidenced by their substantial GitHub popularity, with Docling and MinerU garnering 14.1k and 21.2k stars respectively. Recent advances in specialized models have further enhanced the capabilities of these systems, with Da et al. achieving 96.2 mAP @ IOU for layout detection and Wei et al. attaining a 0.972 F1 score for OCR. These advances enable reliable conversion of documents into semi-structured machine-readable formats (e.g., JSON, Markdown), facilitating downstream applications such as knowledge graph construction.

Knowledge Graph Construction has traditionally followed two approaches: top-down , where domain experts first develop a comprehensive ontology to guide the construction process, and bottomup , where the ontology emerges from manual entity and relation annotations. Both approaches heavily depend on human expertise, requiring deep domain knowledge for ontology design and substantial manual effort for annotation.

Prior to the advent of Large Language Models (LLMs), knowledge graph construction typically prioritized human-driven ontology development, supplemented by specialized deep learning based models (e.g., domain-specific Named Entity Recognition) to partially automate the annotation process. However, this approach faced significant scalability challenges, particularly in ontology development, which required extensive cross-domain expert communication to achieve high-quality knowledge representation.

Recent approaches have explored using LLMs as automated agents to replace human involvement in both annotation and ontology development processes. While frameworks like Langchain 1 offer automated entity and relation extraction, these bottom-up approaches often yield knowledge graphs of insufficient quality without subsequent ontological refinement. Recent research has increasingly recognized the critical role of ontologies in improving knowledge graph construction. For example, SPIRES [1] achieves enhanced performance by strategically incorporating predefined ontologies into prompts to guide LLM-based extraction. Similarly, Text2KGBench [5] proposes a comprehensive framework that combines ontology-based prompt generation, LLM-driven knowledge extraction, and post-processing steps for entity/relation refinement. LLMs4OL [3] focuses on using LLMs to generate ontologies as a preliminary step in the construction process. These works demonstrate that while LLMs offer promising capabilities for automated knowledge graph construction, their effectiveness is substantially improved when guided by well-defined ontological frameworks.

To achieve automatic domain-agnostic knowledge graph construction, several fundamental challenges persist. Large Language Models (LLMs) often lack the deep domain-specific understanding necessary for accurate knowledge representation. Additionally, prompt-based extraction methods introduce non-deterministic behavior, as the quality of extracted knowledge varies significantly based on prompt design. Furthermore, evaluating the quality of automatically constructed knowledge graphs presents its own challenges, as standard metrics are limited and often require validation through the performance of downstream tasks [10].

## 3 System Design

The Docs2KG framework transforms documents into high quality knowledge graphs through a multi-stage pipeline (Figure 1). The system performs (1). metadata extraction and MetadataKG construction, followed by Dual-Path Document Digitization using Docling or MinerU tools to generate standardized outputs (Markdown for texts, JSON for tables, and image files for figures). The digitized content undergoes (2) Layout and (3) Semantic KG construction, with SemanticKG featuring a modular pipeline architecture. (4) A human-in-the-loop quality assurance process refines the resulting multifaceted multimodal knowledge graph.

Multifaceted KG Construction: Metadata KG Our MetadataKG schema formalizes document metadata, which inherently exists in tabular formats across document management systems or within documents themselves, as a directed property graph 𝐺 𝑚𝑒𝑡𝑎𝑑𝑎𝑡𝑎 = ( 𝑉, 𝐸, Φ 𝑣 , Φ 𝑒 ) , where vertices 𝑉 represent document and enumerated metadata entities, and edges 𝐸 denote their relationships. Document entities ( 𝑣 𝑑 ∈ 𝑉 𝑑 ) incorporate standard properties such

1 https://python.langchain.com/v0.1/docs/use\_cases/graph/constructing/

as filenames, alongside other properties like temporal 𝜙 𝑡 ∈ Φ 𝑣 (e.g., creation date) or spatial 𝜙 𝑠 ∈ Φ 𝑣 (e.g., polygons) properties where applicable. Enumerated metadata fields including document types and authorship information are represented as distinct entity types ( 𝑉 𝑡 𝑦𝑝𝑒 , 𝑉 𝑎𝑢𝑡ℎ𝑜𝑟 ⊂ 𝑉 ) and linked to documents via typed edges ( 𝑒 𝑡 , 𝑒 𝑎 ∈ 𝐸 ) , facilitating efficient metadata-driven retrieval and reasoning.

Layout KG Our LayoutKG schema captures document structural hierarchies, which mimic human visual information processing patterns, as a directed property graph 𝐺 𝑙𝑎𝑦𝑜𝑢𝑡 = ( 𝑉, 𝐸, Φ 𝑣 , Φ 𝑒 ) , where vertices 𝑉 represent textual elements of different granularities (e.g., chapters, sections, paragraphs). These vertices are connected through edges 𝑒 ∈ 𝐸 that encode structural relationships ('has-child', 'before', 'after'), enabling hierarchy-aware document traversal and retrieval.

Semantic KG Our SemanticKG schema formalizes domain knowledge and cross-modal relationships as a directed property graph 𝐺 𝑠𝑒𝑚𝑎𝑛𝑡𝑖𝑐 = ( 𝑉, 𝐸, Φ 𝑣 , Φ 𝑒 ) , where vertices 𝑉 represent domain concepts (e.g., geological formations, tectonic events) and multimodal content (e.g., tables, figures, and their textual descriptions). These vertices are connected through edges 𝑒 ∈ 𝐸 that encode semantic relationships ('explains', 'coexists', 'causes'), enabling both knowledge grounding against established geological concepts and hypothesis investigation through novel relationship discovery.

Figure 2: KG edit Interface

<!-- image -->

The implementation complexity varies across our three faceted knowledge graphs. MetadataKG and LayoutKG utilize straightforward rule-based mapping: metadata fields become graph properties, while document elements (sections, paragraphs, tables, figures) are linked through hierarchical and sequential relationships. SemanticKG construction, however, adapts to resource availability through three main pathways: (1) ontology-driven extraction using domain-specific patterns and LLM prompting when ontologies exist [1], (2) entity-list-driven extraction, where traditional NLP methods extract entities from texts based on predefined entity lists, with LLM verification ensuring domain-appropriate extractions, and (3) LLM-assisted dynamic ontology generation from document content and domain context when no prior ontologies exist. This flexible framework enables future integration of specialized Named Entity Recognition (NER), Event, or Causal Event extractors.

Human Verification: The evaluation of KG construction quality faces two fundamental key challenges: (1) There are no standardized metrics for evaluating the quality of the KG constructed from

a given text, and (2) no established thresholds define sufficient KG quality for practical use. Downstream evaluation is time-consuming and hard to scale, limiting KG construction improvements. We propose and developed a human-in-the-loop approach for highquality, cross-domain KG construction (Figure 2). Automatically constructed KGs will be presented through an annotation interface where domain experts can modify both entities and relations (instances and types).

To evaluate KG quality, we propose two simple metric: HumanLLM Opinion Distance 𝐷 = 𝛼 | 𝐸 ℎ △ 𝐸 𝑎 | | 𝐸 ℎ ∪ 𝐸 𝑎 | + 𝛽 | 𝑅 ℎ △ 𝑅 𝑎 | | 𝑅 ℎ ∪ 𝑅 𝑎 | between original and expert-edited KGs, where 𝐸 ℎ , 𝐸 𝑎 represent entity sets, 𝑅 ℎ , 𝑅 𝑎 represent relation sets, △ denotes symmetric difference, and weights 𝛼 + 𝛽 = 1. 𝐷 ∈ [ 0 , 1 ] , where 𝐷 = 0 indicates perfect alignment and 𝐷 = 1 indicates complete disagreement. To quantify each method's contribution and effectiveness, we use contribution rate 𝑐 = R&amp;E contributed by method Total R&amp;E in final result and retention rate

𝑟 = R&amp;E retained after editing Total R&amp;E proposed by method . The annotation interface is free accessible via https://docs2kg.kaiaperth.com/, where you can import, save, edit, and export the unified KG and automatically generate the evaluation metrics.

## 4 Case Studies

Table 1: KG construction evaluation

| Method        | 𝐷    | 𝑐     | 𝑟    |
|---------------|------|-------|------|
| Combined      | 0.25 | -     | -    |
| Entity list   | -    | 0.783 | 0.93 |
| Ontology      | -    | 0.217 | 0.42 |
| Auto-ontology | 0.45 | 1     | 0.55 |

The Western Australian Mineral WAMEX (WAMEX) database from Geological Survey of Western Australia (GSWA) 2 contains over 100,000 geological reports spanning the past century, primarily in PDF format (both scanned and digital). Similar to most enterprise systems, WAMEX maintains well-structured tabular metadata for these reports, including creation dates and geospatial information 3 . We also extract 215,147 point of interest entities cover 67 entities types from its transactional databases, particularly from GSWA MINEDex 4 . Additionally, unlike most enterprises, GSWA realized the value of ontologies early on and has a valuable domain ontology under active development 5 . Trial on a subset of 20 documents from WAMEX, we first establish MetadataKG and LayoutKG through rule-based approaches. For SemanticKG construction, we employ a two-stage process: (1) Entity list-driven extraction followed by Phi3.5 6 as LLM verification agent, and (2) Ontology-based extraction [1] using Phi3.5 as KG construction agent. We also explored automatic ontology creation using Phi3.5, followed by the approach in [1]. Evaluation metrics are shown in Table 1. Another case study focuses on clinical letters from medical practices. Unlike the WAMEX dataset, this collection lacks predefined entity lists and

2 https://wamex.dmp.wa.gov.au/Wamex

3 https://dasc.dmirs.wa.gov.au/home?productAlias=MinExpRepWAMEX

4 https://minedex.dmirs.wa.gov.au/

5 https://vocabulary.gswa.kurrawong.ai/

6 https://huggingface.co/microsoft/Phi-3.5-mini-instruct

domain ontologies, representing a common starting point for many real-world applications. While we process documents through the system, we simultaneously conduct human verification as well as construct entity/relation lists and domain ontologies, practicing bottom-up strategy. So after the automatically, we tested this out with 30 clinic letters.

## 5 Conclusion

We present Docs2KG , a human-LLM collaborative framework for constructing high-quality unified knowledge graphs from heterogeneous enterprise documents. Our approach combines human expertise with LLM-based automation to enhance KG generation while reducing manual effort. The unified multifaceted knowledge graph includes MetadataKG, LayoutKG, and SemanticKG. We propose evaluation metrics to measure the gap between human and automatic pipelines, enabling quick bottleneck identification and targeted improvements. Our WAMEX case study demonstrates the effectiveness of this collaboration, achieving high quality (D=0.25). The high contribution score of the entity list-driven approach suggests that enterprises can achieve decent quality KGs by extracting point of interest entities from their existing transactional databases, which aligns with intuition as most valuable business domain knowledge is already modeled within these databases. This unified framework provides enterprises a practical solution to transform heterogeneous document repositories into high-quality, structured knowledge graphs for various downstream applications.

## References

- [1] J Harry Caufield, Harshad Hegde, Vincent Emonet, Nomi L Harris, Marcin P Joachimiak, Nicolas Matentzoglu, HyeongSik Kim, Sierra Moxon, Justin T Reese, Melissa A Haendel, Peter N Robinson, and Christopher J Mungall. 2024. Structured Prompt Interrogation and Recursive Extraction of Semantics (SPIRES): a method for populating knowledge bases using zero-shot learning. Bioinformatics 40, 3 (Feb. 2024). https://doi.org/10.1093/bioinformatics/btae104
- [2] Cheng Da, Chuwei Luo, Qi Zheng, and Cong Yao. 2023. Vision Grid Transformer for Document Layout Analysis. arXiv:2308.14978 [cs.CV] https://arxiv.org/abs/ 2308.14978
- [3] Hamed Babaei Giglou, Jennifer D'Souza, and Sören Auer. 2023. LLMs4OL: Large Language Models for Ontology Learning. arXiv:2307.16648 [cs.AI] https://arxiv. org/abs/2307.16648
- [4] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, et al. 2020. Retrieval-augmented generation for knowledge-intensive nlp tasks. Advances in Neural Information Processing Systems 33 (2020), 9459-9474.
- [5] Nandana Mihindukulasooriya, Sanju Tiwari, Carlos F. Enguix, and Kusum Lata. 2023. Text2KGBench: A Benchmark for Ontology-Driven Knowledge Graph Generation from Text. arXiv:2308.02357 [cs.CL] https://arxiv.org/abs/2308.02357
- [6] Jiashuo Sun, Chengjin Xu, Lumingyuan Tang, Saizhuo Wang, Chen Lin, Yeyun Gong, Lionel M. Ni, Heung-Yeung Shum, and Jian Guo. 2024. Think-on-Graph: Deep and Responsible Reasoning of Large Language Model on Knowledge Graph. arXiv:2307.07697 [cs.CL] https://arxiv.org/abs/2307.07697
- [7] Deep Search Team. 2024. Docling Technical Report . Technical Report. IBM. https://doi.org/10.48550/arXiv.2408.09869 arXiv:2408.09869
- [8] Bin Wang, Chao Xu, Xiaomeng Zhao, Linke Ouyang, Fan Wu, Zhiyuan Zhao, Rui Xu, Kaiwen Liu, Yuan Qu, Fukai Shang, Bo Zhang, Liqun Wei, Zhihao Sui, Wei Li, Botian Shi, Yu Qiao, Dahua Lin, and Conghui He. 2024. MinerU: An Open-Source Solution for Precise Document Content Extraction. arXiv:2409.18839 [cs.CV] https://arxiv.org/abs/2409.18839
- [9] Haoran Wei, Chenglong Liu, Jinyue Chen, Jia Wang, Lingyu Kong, Yanming Xu, Zheng Ge, Liang Zhao, Jianjian Sun, Yuang Peng, Chunrui Han, and Xiangyu Zhang. 2024. General OCR Theory: Towards OCR-2.0 via a Unified End-to-end Model. arXiv:2409.01704 [cs.CV] https://arxiv.org/abs/2409.01704
- [10] Yuqi Zhu, Xiaohan Wang, Jing Chen, Shuofei Qiao, Yixin Ou, Yunzhi Yao, Shumin Deng, Huajun Chen, and Ningyu Zhang. 2024. LLMs for Knowledge Graph Construction and Reasoning: Recent Capabilities and Future Opportunities. arXiv:2305.13168 [cs.CL] https://arxiv.org/abs/2305.13168