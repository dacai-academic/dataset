## Download

The data files in `data/` are stored with Git LFS. A normal download from the GitHub web page only gives small pointer files, not the datasets. Please use Git with Git LFS instead.

1. Install Git LFS: https://git-lfs.com
2. Run `git lfs install` once on your machine.
3. Clone the repository:

```bash
git clone https://github.com/dacai-academic/dataset.git
cd dataset
```

## Introduction

```
data/bioasq.jsonl ------- BioASQ dataset
data/mediqa_qa.jsonl ------- MEDIQA dataset
data/medmcqa.jsonl ------- MEDMCQA dataset
data/pubmed_labeled.jsonl ------- PQL from PubMedQA dataset
data/pubmedqa.jsonl ------- the subset of PQA from PubMedQA dataset
data/train.jsonl ------- MRB train set
data/val.jsonl ------- MRB val set
```
