1. yuv
atc --model=./mobilenetv2.air --framework=1 --output=garbage_yuv --soc_version=Ascend310B1 --insert_op_conf=./insert_op_yuv.cfg --input_shape="data:1,3,224,224" --input_format=NCHW


2. rgb
atc --model=./mobilenetv2.air --framework=1 --output=garbage_rgb --soc_version=Ascend310B1 --input_shape="data:1,3,224,224" --input_format=NCHW