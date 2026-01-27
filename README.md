# Train and Merge PPOCR model

this repo is to train PPOCR models on custom data, and merge differnet models using different techniques, it was build upon the original repo of PaddleOCR https://github.com/PaddlePaddle/PaddleOCR

## Quick Start
to train your PPOCR-v5 model on custom data, you have to follow these steps
1- prepare your conda envoronment
```bash
conda  create  --name paddleocr python=3.8
python -m pip install paddlepaddle==2.6.0 -i https://mirror.baidu.com/pypi/simple
pip install -r requirements.txt
```

2- Prepare your dataset and annotations file
you should have your dataset split in the form of csv files, The CSV should contain two columns, the first of which contains the path to the image, and the second will contain the ground truth or the text present in that image

After that you should run this command to convert them to the wanted format

```bash
python gen_label.py --mode="rec" —input_path={path to csv file} —output_label=(folder to output txt.file}
```

3- Downloading the pre-trained weights of the model that is required to be finetuned.
you can find the pretrained Russian PPOCR model here https://www.paddleocr.ai/main/version3.x/module_usage/text_recognition.html

4-  Fine Tuning the Model

```bash
python3 tools/train.py -c configs/rec/eslav_PP-OCRv5_mobile_rec.yml -o Global.pretrained_model= {path to pretrained model}/best_accuracy

```

