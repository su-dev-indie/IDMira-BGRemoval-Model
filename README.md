# IDMira-BGRemoval-Model
Checkpoint of BiRefNet-general-bb_swin_v1_tiny downloaded from https://github.com/ZhengPeng7/BiRefNet/releases

Next it is converted to float16 precision:
```
python -m onnxruntime.transformers.optimizer --input BiRefNet-general-bb_swin_v1_tiny-epoch_232.onnx --output BiRefNet-tiny-fp16.onnx --model_type bert --float16
```
