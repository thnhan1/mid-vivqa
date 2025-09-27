# ViVQA mini project

## Implement ViVQA

## Dataset ViVQA 

- dataset schema

```md
---
dataset_info:
  features:
  - name: image
    dtype: string
  - name: id
    dtype: string
  - name: conversations
    dtype: string
  splits:
  - name: train
    num_bytes: 2011122
    num_examples: 11999
  - name: test
    num_bytes: 504924
    num_examples: 3001
  download_size: 794377
  dataset_size: 2516046
configs:
- config_name: default
  data_files:
  - split: train
    path: data/train-*
  - split: test
    path: data/test-*
---
```
## Todo
1. Load dataset folder
2. Parse Conversation
3. Create Validation set from train
4. Prepare image path `./data/coco2014/`
field
```json
{
  "image_path": "./data/coco2014/train2014/COCO_train2014_000000123456.jpg",
  "question": "Có bao nhiêu con mèo?",
  "answer": "2"
}

```
