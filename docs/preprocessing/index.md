---
layout: "docs_with_sidebar"
title: "Text Preprocessing"
permalink: "/docs/preprocessing/"
functions:
  - name: "SegmentationWrapper"
    anchor: "segmentationwrapper"
    url: "/docs/preprocessing/segmentationwrapper/"
    summary: "Base segmentation wrapper class that can be extended for different segmentation tools."
  - name: "SegmentationWrapper.close()"
    anchor: "segmentationwrapper-close"
    url: "/docs/preprocessing/segmentationwrapper/#segmentationwrapper-close"
    summary: "Clean up resources. Call this when done with the segmenter."
  - name: "SegmentationWrapper.reset_user_dict()"
    anchor: "segmentationwrapper-reset_user_dict"
    url: "/docs/preprocessing/segmentationwrapper/#segmentationwrapper-reset_user_dict"
    summary: "Reset the user dictionary to default state."
  - name: "SegmentationWrapper.segment()"
    anchor: "segmentationwrapper-segment"
    url: "/docs/preprocessing/segmentationwrapper/#segmentationwrapper-segment"
    summary: "Segment text into tokens based on the selected strategy."
  - name: "SpacySegmenter"
    anchor: "spacysegmenter"
    url: "/docs/preprocessing/spacysegmenter/"
    summary: "Segmentation wrapper for spaCy models."
  - name: "SpacySegmenter.reset_user_dict()"
    anchor: "spacysegmenter-reset_user_dict"
    url: "/docs/preprocessing/spacysegmenter/#spacysegmenter-reset_user_dict"
    summary: "Reset the spaCy tokenizer's user dictionary."
  - name: "PKUSegmenter"
    anchor: "pkusegmenter"
    url: "/docs/preprocessing/pkusegmenter/"
    summary: "Segmentation wrapper for PKUSeg Chinese text segmentation."
  - name: "PKUSegmenter.reset_user_dict()"
    anchor: "pkusegmenter-reset_user_dict"
    url: "/docs/preprocessing/pkusegmenter/#pkusegmenter-reset_user_dict"
    summary: "Reset the user dictionary by reinitializing PKUSeg without a user dict."
  - name: "JiebaSegmenter"
    anchor: "jiebasegmenter"
    url: "/docs/preprocessing/jiebasegmenter/"
    summary: "Segmentation wrapper for Jieba Chinese text segmentation."
  - name: "JiebaSegmenter.reset_user_dict()"
    anchor: "jiebasegmenter-reset_user_dict"
    url: "/docs/preprocessing/jiebasegmenter/#jiebasegmenter-reset_user_dict"
    summary: "Reset Jieba's dictionary to default state."
  - name: "BertSegmenter"
    anchor: "bertsegmenter"
    url: "/docs/preprocessing/bertsegmenter/"
    summary: "Segmentation wrapper for BERT-based Chinese word segmentation."
  - name: "LLMSegmenter"
    anchor: "llmsegmenter"
    url: "/docs/preprocessing/llmsegmenter/"
    summary: "Segmentation wrapper using Language Model APIs like OpenAI."
  - name: "HanLPSegmenter"
    anchor: "hanlpsegmenter"
    url: "/docs/preprocessing/hanlpsegmenter/"
    summary: "Segmentation wrapper using HanLP 2.x neural tokenizers."
  - name: "NgramSegmenter"
    anchor: "ngramsegmenter"
    url: "/docs/preprocessing/ngramsegmenter/"
    summary: "Dictionary-free segmentation into overlapping character n-grams."
  - name: "NgramSegmenter.reset_user_dict()"
    anchor: "ngramsegmenter-reset_user_dict"
    url: "/docs/preprocessing/ngramsegmenter/#ngramsegmenter-reset_user_dict"
    summary: "Remove all user dictionary words."
  - name: "create_segmenter()"
    anchor: "create-segmenter"
    url: "/docs/preprocessing/create-segmenter/"
    summary: "Create a segmenter based on the specified backend."
  - name: "print_pos_tags()"
    anchor: "print-pos-tags"
    url: "/docs/preprocessing/print-pos-tags/"
    summary: "Print POS (Part-of-Speech) tag documentation for segmentation backends."
  - name: "normalize()"
    anchor: "normalize"
    url: "/docs/preprocessing/normalize/"
    summary: "Normalize Chinese text with specified options."
has_examples: true
import_from: ['qhchina.preprocessing.segmentation', 'qhchina.preprocessing.normalization']
---

# Text Preprocessing

Chinese text lacks explicit word boundaries, making segmentation (tokenization) a necessary first step for most text analysis tasks. The quality of segmentation directly affects downstream analysis, and different segmenters perform better on different text types. The `qhchina.preprocessing` module provides Chinese text segmentation with various backends (spaCy, jieba, pkuseg, HanLP, BERT, LLMs, and dictionary-free n-grams) and processing strategies.

```python
from qhchina.preprocessing.segmentation import create_segmenter

segmenter = create_segmenter(backend="spacy", strategy="sentence")
sentences = segmenter.segment("深度学习正在改变世界。自然语言处理是其中一个领域。")
# [['深度', '学习', '正在', '改变', '世界', '。'], ['自然', '语言', '处理', '是', '其中', '一个', '领域', '。']]
```

## Examples

**Basic Segmentation**

```python
from qhchina.preprocessing.segmentation import create_segmenter

# Create a segmenter with default settings
segmenter = create_segmenter(backend="spacy")

# Segment a single text
text = "量子计算将改变密码学的未来"
tokens = segmenter.segment(text)
print(tokens)
# Output: ['量子', '计算', '将', '改变', '密码学', '的', '未来']

# Process sentence by sentence
segmenter = create_segmenter(backend="spacy", strategy="sentence")
long_text = """古代文明的天文观测记录。
量子纠缠现象的神奇特性。
人类意识的哲学讨论。"""
sentences = segmenter.segment(long_text)
# Output: [['古代', '文明', '的', '天文', '观测', '记录', '。'], ...]
```

**With Filters and Custom Dictionary**

```python
from qhchina.helpers import load_stopwords

# Load stopwords
stopwords = load_stopwords("zh_sim")

# Create segmenter with filters
segmenter = create_segmenter(
    backend="spacy",
    model_name="zh_core_web_sm",
    strategy="sentence",
    user_dict=["量子计算", "深度学习"],
    filters={
        "min_word_length": 2,
        "excluded_pos": ["NUM", "SYM"],
        "stopwords": stopwords
    }
)

# Segment text
text = "深度学习模型理解复杂语境。量子计算改变加密技术。"
sentences = segmenter.segment(text)
```

**N-gram Segmentation**

The `ngram` backend needs no models or dictionaries: it cuts runs of Chinese characters into single characters (the default, `n=1`) or overlapping character n-grams. This is useful for texts that trained segmenters handle poorly, such as Classical Chinese. Words in `user_dict` are kept whole.

```python
from qhchina.preprocessing.segmentation import create_segmenter

# Single characters (default)
segmenter = create_segmenter(backend="ngram")
segmenter.segment("天下大乱")
# ['天', '下', '大', '乱']

# Overlapping character bigrams
segmenter = create_segmenter(backend="ngram", n=2)
segmenter.segment("天下大乱")
# ['天下', '下大', '大乱']

# Keep names and titles intact
segmenter = create_segmenter(
    backend="ngram",
    strategy="sentence",
    user_dict=["司马光", "尚书省"],
)
segmenter.segment("司马光任尚书省官。")
# [['司马光', '任', '尚书省', '官', '。']]
```

**Integration with Analytics**

```python
from qhchina.preprocessing.segmentation import create_segmenter
from qhchina.analytics.topicmodels import LDAGibbsSampler
from qhchina.helpers import load_texts, load_stopwords

# Load stopwords
stopwords = load_stopwords("zh_sim")

# Create segmenter
segmenter = create_segmenter(
    backend="jieba",
    strategy="sentence",
    filters={"stopwords": stopwords, "min_word_length": 2}
)

# Load and process texts
texts = load_texts(["file1.txt", "file2.txt"])
all_sentences = []
for text in texts:
    sentences = segmenter.segment(text)
    all_sentences.extend(sentences)

# Use with topic modeling
lda = LDAGibbsSampler(n_topics=10, min_word_count=5)
lda.fit(all_sentences)

# Get topics
topics = lda.get_topics(n_words=10)
```


---

## API Reference

<!-- API-START -->

### API Index

Select a symbol to view full documentation:

- [`SegmentationWrapper`](/docs/preprocessing/segmentationwrapper/) - Base segmentation wrapper class that can be extended for different segmentation tools.
- [`SegmentationWrapper.close()`](/docs/preprocessing/segmentationwrapper/#segmentationwrapper-close) - Clean up resources. Call this when done with the segmenter.
- [`SegmentationWrapper.reset_user_dict()`](/docs/preprocessing/segmentationwrapper/#segmentationwrapper-reset_user_dict) - Reset the user dictionary to default state.
- [`SegmentationWrapper.segment()`](/docs/preprocessing/segmentationwrapper/#segmentationwrapper-segment) - Segment text into tokens based on the selected strategy.
- [`SpacySegmenter`](/docs/preprocessing/spacysegmenter/) - Segmentation wrapper for spaCy models.
- [`SpacySegmenter.reset_user_dict()`](/docs/preprocessing/spacysegmenter/#spacysegmenter-reset_user_dict) - Reset the spaCy tokenizer's user dictionary.
- [`PKUSegmenter`](/docs/preprocessing/pkusegmenter/) - Segmentation wrapper for PKUSeg Chinese text segmentation.
- [`PKUSegmenter.reset_user_dict()`](/docs/preprocessing/pkusegmenter/#pkusegmenter-reset_user_dict) - Reset the user dictionary by reinitializing PKUSeg without a user dict.
- [`JiebaSegmenter`](/docs/preprocessing/jiebasegmenter/) - Segmentation wrapper for Jieba Chinese text segmentation.
- [`JiebaSegmenter.reset_user_dict()`](/docs/preprocessing/jiebasegmenter/#jiebasegmenter-reset_user_dict) - Reset Jieba's dictionary to default state.
- [`BertSegmenter`](/docs/preprocessing/bertsegmenter/) - Segmentation wrapper for BERT-based Chinese word segmentation.
- [`LLMSegmenter`](/docs/preprocessing/llmsegmenter/) - Segmentation wrapper using Language Model APIs like OpenAI.
- [`HanLPSegmenter`](/docs/preprocessing/hanlpsegmenter/) - Segmentation wrapper using HanLP 2.x neural tokenizers.
- [`NgramSegmenter`](/docs/preprocessing/ngramsegmenter/) - Dictionary-free segmentation into overlapping character n-grams.
- [`NgramSegmenter.reset_user_dict()`](/docs/preprocessing/ngramsegmenter/#ngramsegmenter-reset_user_dict) - Remove all user dictionary words.
- [`create_segmenter()`](/docs/preprocessing/create-segmenter/) - Create a segmenter based on the specified backend.
- [`print_pos_tags()`](/docs/preprocessing/print-pos-tags/) - Print POS (Part-of-Speech) tag documentation for segmentation backends.
- [`normalize()`](/docs/preprocessing/normalize/) - Normalize Chinese text with specified options.

<!-- API-END -->
