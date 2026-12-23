# Waste classification

Classify organic vs recyclable waste images with VGG16 transfer learning.

## Run

```bash
cd /Users/abhishek/Documents/waste-classification
source .venv/bin/activate
jupyter notebook "Final Proj-Classify Waste Products Using TL FT.ipynb"
```

The completed notebook already has outputs. Re-run all cells if you want to retrain. Dataset download and both training passes take a few minutes on this machine.

## Files

- `Final Proj-Classify Waste Products Using TL FT.ipynb` — project notebook
- `O_R_tlearn_vgg16.keras` — frozen-backbone model
- `O_R_tlearn_fine_tune_vgg16.keras` — fine-tuned model
- `o-vs-r-split/` — train/test images
