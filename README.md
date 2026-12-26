# Deep Learning Study Portfolio

Seven Python notebooks from my deep learning coursework. Start with the XOR notebook to follow a small example of backpropagation before moving to images.

| Study | Notebook | Main libraries |
|---|---|---|
| 1 | [Basic preprocessing and resizing](Study01/Basic_Preprocessing/notebooks/Basic.ipynb) | NumPy, pandas, Matplotlib, scikit-learn, PyTorch and torchvision |
| 2 | [Single-layer perceptron](Study02/Single_Layer/notebooks/Single_layer.ipynb) | NumPy and Matplotlib |
| 3 | [MLP and backpropagation on XOR](Study03/MLP_Backprop/notebooks/MLP_Backprop.ipynb) | NumPy and Matplotlib |
| 4 | [Room image classification](Study04/Room-classification/notebooks/Room_Classification.ipynb) | Pillow, PyTorch, torchvision, scikit-learn, NumPy and Matplotlib |
| 5 | [Gradient descent on images](Study05/Gradient-Descent/notebooks/Gradient_Descent.ipynb) | OpenCV, TensorFlow, scikit-learn, NumPy and Matplotlib |
| 6 | [Backpropagation heuristics](Study06/Heuristics/notebooks/Heuristics_BackProp.ipynb) | PyTorch, scikit-learn, NumPy and Matplotlib |
| 7 | [CNN basics on MNIST](Study07/CNN-Basic/CNN-BASICs.ipynb) | PyTorch, torchvision, NumPy, Matplotlib and seaborn |

## Running a notebook

1. Use a separate working copy so that saving figures leaves the original study outputs intact. Open the notebook in Colab or a Python notebook environment with the libraries listed above.
2. Studies 1–6 include a Google Drive mount and a personal base directory. In Colab, set that directory to your own study folder. Locally, skip the Colab import and mount, then set `base_path` or `BASE_PATH` to the directory containing the study's `notebooks` folder. Check the remaining input and output paths before running.
3. For Study 4, keep the three room folders under `dataset`. Study 5 expects local images under `dataset/train`, which is absent from this repository. Review that study as a worked example unless you have matching inputs. Study 7 uses torchvision's MNIST loader.
4. Run cells in order. The saved figures and notebook outputs describe individual coursework runs. The environment versions are not locked, and the studies do not form a controlled comparison across models.
