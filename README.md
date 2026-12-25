# Code for BERT training on the MLM task
The code in this repository was used to train the first BERT models for Ossetic (HuggingFace [1](https://huggingface.co/AlexeySorokin/ossbert-onc-unlab-from_multilingual-bs64-5epochs), [2](https://huggingface.co/AlexeySorokin/ossbert-onc-unlab-bs64-5epochs); [paper](https://arxiv.org/abs/2607.04895)).

## Installation
```bash
git clone https://github.com/ania3000/Bert-MLM-training.git
%cd Bert-MLM-training
pip install -r requirements.txt
```
## Training
```bash
python train.py \
    --output_dir "/your-path" \
    --hf_token "your_hf_token" \
    --model_name "google-bert/bert-base-multilingual-cased" \
    --tokenizer_name "your-username/tokenizer" \
    --dataset_name "your-username/dataset" \
    --hub_model_id "your-username/model-name" \
    --learning_rate 5e-5 \
    --per_device_train_batch_size 8 \
    --per_device_eval_batch_size 8 \
    --num_train_epochs 5 \
    --eval_steps 200 \
    --save_steps 200 \
```

