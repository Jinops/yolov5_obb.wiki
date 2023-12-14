# Numpy problems

## Error: `The DType <class 'numpy._IntegerAbstractDType'> could not be promoted by <class 'numpy.dtypes.StrDType'>.`
- Full context: 
```
The DType <class 'numpy._IntegerAbstractDType'> could not be promoted by <class 'numpy.dtypes.StrDType'>. 
This means that no common DType exists for the given inputs. 
For example they cannot be stored in a single array unless the dtype is 'object'. 
The full list of DTypes is: (<class 'numpy._IntegerAbstractDType'>, <class 'numpy.dtypes.StrDType'>)
```
- Fix: [290042d](https://github.com/Jinops/yolov5_obb/commit/290042db808c591f704c0ca11f63d6fb25788038#diff-9963193f39b43b9cfb35ddf270b57ea89d7f4e464d38cb2dec5b22174d0c79f2R982)

## Error: `module 'numpy' has no attribute 'int'`
- Full context:
```
Traceback (most recent call last):
  File "D:\Code\conveyor-alignment-robot\model\yolov5_obb\train.py", line 633, in <module>
    main(opt)
  File "D:\Code\conveyor-alignment-robot\model\yolov5_obb\train.py", line 530, in main
    train(opt.hyp, opt, device, callbacks)
  File "D:\Code\conveyor-alignment-robot\model\yolov5_obb\train.py", line 213, in train
    train_loader, dataset = create_dataloader(train_path, imgsz, batch_size // WORLD_SIZE, gs, names, single_cls,
  File "D:\Code\conveyor-alignment-robot\model\yolov5_obb\utils\datasets.py", line 101, in create_dataloader
    dataset = LoadImagesAndLabels(path, names, imgsz, batch_size,
  File "D:\Code\conveyor-alignment-robot\model\yolov5_obb\utils\datasets.py", line 453, in __init__
    bi = np.floor(np.arange(n) / batch_size).astype(np.int)  # batch index
  File "d:\Programs\anaconda3\envs\yolo_obb\lib\site-packages\numpy\__init__.py", line 338, in __getattr__
    raise AttributeError(__former_attrs__[attr])
AttributeError: module 'numpy' has no attribute 'int'
```

- Fix: [290042d](https://github.com/Jinops/yolov5_obb/commit/290042db808c591f704c0ca11f63d6fb25788038) (change `np.int` to `np.int32`)
- Ref: [issues](https://github.com/hukaixuan19970627/yolov5_obb/issues/571)

## Error: `'list' object has no attribute 'tolist'`
- Fix: [efc2587](https://github.com/Jinops/yolov5_obb/commit/efc25879d4868c917183bff0229ed5aa54e40573)
- Ref: [issues](https://github.com/hukaixuan19970627/yolov5_obb/issues/375)

# Other problems

## Error on installing `nms_rotated`
- `THC/THC.h: No such file or directory`
- Fix: [9902ac4](https://github.com/Jinops/yolov5_obb/commit/9902ac459d5d75fa5a0eec0293009e9e50fe8d71) (Replace `nms_rotated`)
- Ref: https://github.com/hukaixuan19970627/yolov5_obb/issues/607#issuecomment-1763285095
