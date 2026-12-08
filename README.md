# CNN Transfer Learning Benchmarks

A three-phase computational intelligence project on image classification. It starts with a CNN trained on CIFAR-10, tunes the baseline, and compares transfer learning on Caltech-101 and a three-class horse, cat, and dog dataset. The transfer experiments compare a frozen backbone with partial fine-tuning and include three ImageNet-pretrained architectures.

## Run

Use Python 3.11. Create and activate a virtual environment, then launch JupyterLab from the repository root.

~~~sh
python -m pip install -r requirements.txt
jupyter lab
~~~

Keras downloads CIFAR-10 and the ImageNet weights when the relevant notebooks run. For transfer experiments, place the 101 Caltech object-class folders in `data/caltech101/` and the `cats/`, `dogs/`, and `horses/` folders in `data/hcd_dataset/`. Each class folder should contain JPEG images. For Caltech-101, leave the optional background class out of the input directory.

## Experiments

| Phase | Notebook or notebooks | Output |
| --- | --- | --- |
| 1. Baseline | [CIFAR-10 baseline](notebooks/01-cifar10-baseline.ipynb) | Training curves and evaluation |
| 2. Tuning | [CIFAR-10 tuning](notebooks/02-cifar10-tuning.ipynb) | Training log and `outputs/cifar10.keras` |
| 3. CIFAR-10 transfer | Caltech-101 [frozen](notebooks/03-caltech101-frozen.ipynb) and [fine-tuned](notebooks/04-caltech101-finetuned.ipynb), horse/cat/dog [frozen](notebooks/05-hcd-frozen.ipynb) and [fine-tuned](notebooks/06-hcd-finetuned.ipynb) | Classifier comparisons |
| 3. ImageNet transfer | Caltech-101 [EfficientNetB0](notebooks/07-caltech101-efficientnet.ipynb), [MobileNetV2](notebooks/08-caltech101-mobilenet.ipynb) and [ResNet50](notebooks/09-caltech101-resnet.ipynb) | ImageNet backbone comparisons |
| 3. ImageNet transfer | Horse/cat/dog [EfficientNetB0](notebooks/10-hcd-efficientnet.ipynb), [MobileNetV2](notebooks/11-hcd-mobilenet.ipynb) and [ResNet50](notebooks/12-hcd-resnet.ipynb) | ImageNet backbone comparisons |

Run the tuning notebook before notebooks 03–06 to produce the checkpoint they load. The pretrained ImageNet experiments can run independently. Each transfer notebook generates its train, validation, and test splits under `outputs/`. If you change the input data, use fresh output directories for those splits. The example-inference cells run when the corresponding sample images are present in `data/examples/`.

## Recorded results

The [results folder](results/) contains the original hyperparameter comparison logs, including [CIFAR-10 tuning](results/cifar10-tuning.txt), [EfficientNetB0](results/efficientnet-tuning.txt), [MobileNetV2](results/mobilenet-tuning.txt), and [ResNet50](results/resnet-tuning.txt). The [assignment brief](reports/assignment-brief.fa.pdf) is in Persian.

![Recorded CIFAR-10 training and validation accuracy](results/cifar10-accuracy.png)
