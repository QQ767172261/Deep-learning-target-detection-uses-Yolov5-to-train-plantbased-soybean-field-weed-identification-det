深度学习目标检测使用Yolov5训练植物类大豆田间杂草识别检测数据集，识别大豆植株/杂草的检测，从数据训练到模型推理及可视化
@[toc]

大豆田间杂草识别检测数据集VOC yolo数据集 共900张![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/14b6aa01e07840a2b87c83dd44a40598.png)

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e24278de58a94b47ab79719d7c97a111.png)
大豆田间杂草识别检测数据集VOC yolo 900张

| 类别 | 数量 |
| ---- | ---- |
| soy plant（大豆植株） | 645 |
| weed（杂草） | 627 |

以YOLOv5为例来展示如何进行模型训练、评估及推理。以下是详细的步骤和代码示例。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6cbc027d2e3542588ba431a668cfc286.png)

### 1. 环境准备

首先确保安装了必要的依赖项：

```bash
pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu113
git clone https://github.com/ultralytics/yolov5.git
cd yolov5
pip install -r requirements.txt
```
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/26a05e30050849d6886d03908ab22f64.png)

### 2. 数据准备

sikao，数据集为VOC格式且已转换为YOLO格式。我们需要创建一个`data.yaml`文件来定义数据集路径和类别信息。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/92828650f15448b780d1f4bba83c80fd.png)

#### 创建`data.yaml`文件：

```yaml
train: ./path/to/train/images
val: ./path/to/val/images

nc: 2  # 类别数量
names: ['soy_plant', 'weed']
```

请确保将上述路径替换为实际的路径。

### 3. 划分数据集

如果尚未划分训练集和验证集，可以使用以下脚本进行划分：

```python
import os
import random
import shutil

# 设置路径
dataset_dir = './path/to/dataset'
train_dir = './path/to/train'
val_dir = './path/to/val'
split_ratio = 0.8

# 创建目录
os.makedirs(os.path.join(train_dir, 'images'), exist_ok=True)
os.makedirs(os.path.join(train_dir, 'labels'), exist_ok=True)
os.makedirs(os.path.join(val_dir, 'images'), exist_ok=True)
os.makedirs(os.path.join(val_dir, 'labels'), exist_ok=True)

# 获取所有图片文件名
image_files = [f for f in os.listdir(dataset_dir) if f.endswith('.jpg')]
random.shuffle(image_files)

# 划分数据集
split_idx = int(len(image_files) * split_ratio)
for i, image_file in enumerate(image_files):
    src_image = os.path.join(dataset_dir, image_file)
    src_label = os.path.join(dataset_dir, image_file.replace('.jpg', '.txt'))
    
    if i < split_idx:
        dst_dir = train_dir
    else:
        dst_dir = val_dir
    
    shutil.copy(src_image, os.path.join(dst_dir, 'images', image_file))
    shutil.copy(src_label, os.path.join(dst_dir, 'labels', image_file.replace('.jpg', '.txt')))
```

### 4. 模型训练

使用YOLOv5进行训练：

```bash
python train.py --img 640 --batch 16 --epochs 100 --data path/to/data.yaml --weights yolov5s.pt
```

### 5. 评估

训练完成后，可以使用以下命令对验证集进行评估并生成预测结果的可视化：

```bash
python val.py --weights runs/train/exp/weights/best.pt --data path/to/data.yaml --img 640 --task val
```

这将在指定的输出目录中生成带有边界框的图像，以及每个检测结果的置信度分数。

### 6. 推理

对于新的图片或视频流，你可以使用类似的命令进行推理：

```bash
python detect.py --weights runs/train/exp/weights/best.pt --source ./path/to/new/image.jpg --conf-thres 0.5 --save-txt --save-conf
```

### 7. 完整的操作流程

#### 步骤概述：
1. **环境搭建**：安装必要的依赖。
2. **数据准备**：确保数据集按要求组织，并创建`data.yaml`文件。
3. **数据集划分**：如有必要，使用脚本划分训练集和验证集。
4. **模型训练**：使用YOLOv5进行模型训练。
5. **评估**：在验证集上评估模型性能。
6. **推理**：使用训练好的模型对新数据进行推理。

### 示例代码总结

这里提供了一个完整的流程，包括从环境配置到数据准备、模型训练、评估以及推理的具体实现。确保你按照实际情况调整路径和其他参数设置。如果有任何疑问或需要进一步的帮助，请随时提问！

这样的化，可以有效地使用YOLOv5处理大豆田间杂草识别检测任务。
