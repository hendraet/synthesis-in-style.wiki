## Train Segmenter

- Balance resulting dataset using `scripts/balance_segmentation_train_gt.py`
- Run training using `stylegan_code_finder/train.py`
- make sure that correct color map is passed as argument
- training can be configured in the `.yaml` files `configs/segmenter/`
- If you want to log training using WandB:
    - Make an account
    - Set environment variable `WANDB_API_KEY` to your API key
    - Set `--wandb-project-name` (and `--wandb-entity`) correctly

## Evaluation

**TODO**
