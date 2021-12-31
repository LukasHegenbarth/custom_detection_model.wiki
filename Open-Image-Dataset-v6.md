# Open Image Dataset
See [official homepage](https://storage.googleapis.com/openimages/web/index.html) for more information or if you wish to download custom parts of the dataset.

# Downlaod Open Image Dataset
Downlaod data from [CVDF Foundation](https://github.com/cvdfoundation/open-images-dataset#download-images-with-bounding-boxes-annotations) and corresponding Annotations and Metadata from [Open Image Download Website](https://storage.googleapis.com/openimages/web/download.html).

This may take some time as the dataset is around 520GB in total!

# Convert Dataset to TFRecord Files

To convert the raw dataset to TFRecord files use the script offered by [Tensorflow detection API](https://github.com/tensorflow/models) like the following example:

```
python3 <path-to-object-detection-api>/models/research/object_detection/dataset_tools/create_oid_tf_record.py \
--input_box_annotations_csv=<path_to_openimage_bbox_annotations>/validation-annotations-bbox.csv \
--input_image_label_annotation_csv=<path_to_openimage_human_imagelabels>validation-annotations-human-imagelabels-boxable.csv \
--input_images_directory=<path_to_openimage_image_folder>validation \
--input_label_map=<path_to_object_detection_API>/models/research/object_detection/data/oid_v4_label_map.pbtxt \
--output_tf_record_path_prefix=<path_to_output_folder> \
--num_shards=<total_GB_of_input_data_divided_by_200MB>
```


num_shards: creates n tfrecord files for the input dataset, this makes it easier to handle. The tfrecord files should have 100-200MB

**NOTE**: If you set num_shards to more than 1024 you will probably get the error "too many files opened". This is due to Ubuntus soft limit of 1024 open files at the same time. You can change this value temporarily by typing:

```
ulimit -n 4096
```

This will change the max limit of open files to 4096 for the session in this terminal