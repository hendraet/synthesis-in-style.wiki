## Train a StyleGAN

**TODO**

## Create a Segmentation

- Execute `create_semantic_segmentation.py` which can be found under `stylegan_code_finder`
- If you get an `OpenBLAS Warning` you can either prepend the command with `OMP_NUM_THREADS=1` to turn of multithreading or recompile OpenBLAS from source with `USE_OPENMP=1`
- Use the best checkpoint of the trained StylGAN model
- As `--cluster-range` 20 to 24 seems to be sufficient, but more clusters should work out, too. This will however increase the time needed to label the clusters.
- Will generate 100 images by default -- can be increased using `-n` flag
- This will create a `semantic_segmentation` directory in the directory of the StyleGAN model
- Take a look at the images in `cluster_images` and check that the images have the desired properties (e.g. handwriting is present)
- Determine where cluster colors correlate best with the desired segmentation


Example command: 

`python3 create_semantic_segmentation.py /style_gan_models/wpi_auction_catalogues_swagan_balanced_train/2021-08-10T11:49:29.165586/checkpoints/100000.pt -c 20 24 --destination /style_gan_models/wpi_auction_catalogues_swagan_balanced_train/2021-08-10T11:49:29.165586/semantic_segmentation`

## Label Clusters

### Starting the Wep App

- Edit server config under `semantic_labeller/configs/server_config.json` and insert the correct model path as well as the desired number of clusters
- Start the flask application `semantic_labeller/configs/server_config.json`

### UI

- Web app displays the clusters for the layers of the StyleGAN network as well as the original image in the bottom right
- Left image will always show the original segmentation; right image can be labelled by selecting a colour from the palette at the bottom
- Use laft/right arrow key to navigate
- Clusters of the labelled image can be reverted to original colour by clicking on the cluster in the original image

### How to Label

- What you need:
    - Information about structure:
      - usually contained in last layers (256x256, sometimes also 128x128)
      - should be labelled so that information is separated from background
      - arbitrary colour can be chosen for the information (has to be the same class colour that is passed to `classify_fine_grained_boxes()` - current default is "printed text")
    - Semantic information:
      - usually a little higher layer-wise (128x128, 64x64)
      - try to identify cluster that can separate all the different classes you want to discern and label these
      - keep in mind that during dataset creation multiple layers can be combined and not a single layer has to be perfect
- Save the labelled images
- Verify the resulting JSON: key-value map for labelled layers should only have class strings as value (no integers)

## Create Dataset

### Config

- Dataset creation can be controlled using a JSON file (examples are in in `stylegan_code_finder/dataset_creation`)
- `class_to_color_map`: dict that maps classes of the clustering JSON to colors
- `keys_for_finegrained_segmentation`: list of layers that are used to discern background from actual information, i.e. layers that contain structural information 
- `keys_for_class_determination`:
  - list of all the layers that help in deciding the label of clusters/pixels, i.e. layers that contain semantic information
  - **It is important that these layers contain the class labels for all classes that should be in the final segmentation.**
- `keys_to_merge`:
  - dict that maps a layer index to a list of layers
  - "bitwise or" the given layers and store the result in the layer that acts as dict key
- `seed`: seed for randomness
- `segmenter_type`:
  - a string that selects the segmenter
  - different segmenters should be a subclass of `DatasetSegmenter` and must be made available in `create_dataset.py:build_dataset()`
  - chose between `black_white_handwritten_printed` and `dataset_gan`
- `only_keep_overlapping` will discard all contours that are present in only one layer.
This helps to reduce noise because often noisy contours are only present in one layer.
- `min_class_contour_area` specifies how many pixels a contour has to span to be kept in the final segmentation.
This option can also be used to remove fine-grained noise.

### Workflow

- First, run `create_dataset.py` with the `--debug` flag and verify results
- If the results contain wrong labels or noise: adapt config or relabel clusters
- Otherwise: create a dataset that has approximately 100,000 images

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
