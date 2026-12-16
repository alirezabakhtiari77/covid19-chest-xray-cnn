# COVID-19 classification from chest X-rays

I adapted an existing CNN based on [this IEEE paper](https://doi.org/10.1109/ANDESCON50619.2020.9272079) to classify chest X-rays as COVID or non-COVID. I used TensorFlow and Keras.

One thing I had to watch out for was how to split the data. Some of the 3,000 images were rotated copies of the same X-ray. If one copy ended up in training and another in testing, the model would have already seen almost the same image.

The notebook groups these copies by filename and checks for identical images under different names. I didn't have patient IDs, so I couldn't check whether different X-rays from the same person ended up in separate sets.

## Results

I trained the model for 50 epochs. The best validation accuracy was 89.86% at epoch 12. That model got **265 out of 295 test images right (89.83%)**, with a ROC AUC of 0.969.

![Training and validation accuracy](results/accuracy.png)

[Full results and confusion matrix](results/RESULTS.md)

## Running the project

The dataset and trained model aren't included. I used Python 3.12.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

1. Put `Dataset_Resized2` next to the notebooks. It should contain `Corona-Resized` and `Not-Covid-Resized`. Keep the original filenames.
2. Run `Covid_checking_data.ipynb` to check for unreadable images.
3. Run `Covid_DL_project_final.ipynb` from top to bottom to train and test the model.

Skip `Resizing & Rotation.ipynb` if your images are already preprocessed.

This is a learning project and isn't intended for medical diagnosis.
