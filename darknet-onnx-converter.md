先轉換成tensorflow再轉成onnx  
1. 轉成tensorflow
You need DarkFlow to convert YOLOv1 and YOLOv2 models to TensorFlow. To install DarkFlow:

    Install DarkFlow required dependencies.
    Clone DarkFlow git repository:
    git clone https://github.com/thtrieu/darkflow.git
    Go to the root directory of the cloned repository:
    cd darkflow
    Install DarkFlow using the instructions from the README.md file in the DarkFlow repository.

Convert DarkNet* YOLOv1 or YOLOv2 Model to TensorFlow*

To convert YOLOv1 or YOLOv2 model to TensorFlow, go to the root directory of the cloned DarkFlow repository and run the following command:
python3 ./flow --model <path_to_model>/<model_name>.cfg --load <path_to_model>/<model_name>.weights --savepb

If the model was successfully converted, you can find the <model_name>.meta and <model_name>.pb files in built_graph subdirectory of the cloned DarkFlow repository.

File <model_name>.pb is a TensorFlow representation of the YOLO model.


參考:  
https://docs.openvinotoolkit.org/2019_R1/_docs_MO_DG_prepare_model_convert_model_tf_specific_Convert_YOLO_From_Tensorflow.html#install-darkflow  
https://github.com/linghu8812/tensorrt_inference/blob/master/Yolov4/export_onnx.py  