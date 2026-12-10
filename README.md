# DSCI 552 Final Project

This repo has my DSCI 552 Final Project on transfer learning for image classification.

The executed notebook is located at:

```text
notebook/Satish_Manvika_Final_Project.ipynb
```

## Dataset
The image dataset isn't included in this repo because it has more than 19,000 images and is too large to store efficiently in GitHub. The dataset was provided separately. To run the notebook locally, place the dataset in the following structure:

```text
data/
├── seg_train/
│   ├── buildings/
│   ├── desert/
│   ├── forest/
│   ├── glacier/
│   ├── mountain/
│   ├── sea/
│   └── street/
└── seg_test/
    ├── buildings/
    ├── desert/
    ├── forest/
    ├── glacier/
    ├── mountain/
    ├── sea/
    └── street/
```

The `data/` directory, model checkpoints, and other generated training files are excluded from this repo because of their size. All required executed results and outputs should be included in the most recent version of the notebook.

## Dependencies
The required Python packages are listed in `requirements.txt`.

## AI Use Disclosure
The AI-use disclosure is included in:

```text
DSCI_552_Final_Project_AI_Use_Log.pdf
```
