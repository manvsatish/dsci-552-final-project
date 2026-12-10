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

## Running Locally
Before running the notebook locally, place the dataset from dropbox in the `data/` directory using the structure shown above. 

Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook notebook/Satish_Manvika_Final_Project.ipynb
```

Training all four models is computationally expensive on a CPU, so I would recommend using a GPU-enabled environment like Google Colab.

## Running in Google Colab

Upload the compressed dataset archive to the following location in Google Drive:

```text
MyDrive/dsci552-final-project/dsci552_final_data.zip
```

The archive should have the `data/seg_train/` and `data/seg_test/` directories (similar to if you were running it locally). Open the notebook in Google Colab and select a GPU runtime. The notebook mounts Google Drive, copies and extracts the archive into temporary Colab storage, and verifies the dataset automatically.

The expected image counts are:

```text
Training images: 16,034
Test images: 3,400
```

## Google Colab
To run the notebook in Google Colab, upload the compressed dataset archive to:

`MyDrive/dsci552-final-project/dsci552_final_data.zip`

The archive should contain `data/seg_train/` and `data/seg_test/`. The notebook mounts Google Drive and extracts the data into temporary Colab storage automatically.

## AI Use Disclosure
The AI-use disclosure is included in:

```text
DSCI_552_Final_Project_AI_Use_Log.pdf
```
