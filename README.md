# human-activity-recognition

Classifying human activities (walking, walking upstairs, walking downstairs, sitting, standing, laying) from smartphone accelerometer data, and testing the model on data recorded on our own phones.

## Notebooks

| Notebook | What it covers |
|---|---|
| `01_exploration_and_pca.ipynb` | Waveforms per activity; static vs dynamic activities with simple thresholds; PCA on total acceleration, on TSFEL features and on the dataset's own features |
| `02_decision_tree_raw_vs_tsfel.ipynb` | Decision trees on raw accelerometer windows, on TSFEL features and on the provided features, compared at several tree depths |
| `03_real_world_test.ipynb` | Running the trained model on activities we recorded ourselves (`final test data/`) |

## Data

- `Combined/`: accelerometer readings per subject and activity, built from the [UCI HAR dataset](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones) by `CombineScript.py`.
- `final test data/`: our own recordings, used in notebook 03.
- The raw UCI HAR dataset isn't included because of its size. To rebuild `Combined/`, download it, unzip it here as `UCI HAR Dataset/`, and run `python CombineScript.py`.
- `MakeDataset.py` turns `Combined/` into train and test arrays.

## Run it

```bash
pip install numpy pandas matplotlib scikit-learn tsfel
```
