### 1. 개발 과정

```
모델 -> 최적화(tensorflow lite) -> 파일 -> 안드로이드(java)

> 학습된 파일을 안드로이드로 연동시키는 것이 중요함 (인터페이스 사용)
```

* MNIST 이미지
```
까만 배경에 흰 글씨로 사용해야 함.
```

* Pre Trained Model
```
요즘에는 사전에 학습이 진행된 모델을 배포함
```



### 2. 모델 학습
* ex) 개와 고양이 분류
```
compile 시 loss= 옵션을 'binary_crossentropy'로 설정해야 함.


MNIST 숫자 구분은 'categorical_crossentropy'
```

* keras 모델 저장 방법 (SavedModel, HDF5)
```
mlp_model 저장

> SavedModel (tensorflow v2는 이 방법 권장)

tf.saved_model.save(mlp_model, "./지정 경로/")
또는
mlp_model.save("./지정 경로/")


> HDF5 포맷으로 저장

mlp_model.save("./파일명.h5")
```

* keras 모델 불러오기
```
> SavedModel 불러오기
saved_model = tf.keras.models.load_model("./저장된 폴더 경로/")

> HDF5 모델 불러오기
h5_model = tf.keras.models.load_model("./파일명.h5")
```


* CLI 환경에서의 모델 변환
> SavedModel
```
(tflite_convert 명령어 사용)

tflite_convert --saved_model_dir = SavedModel 폴더 경로 --output_file = 생성할 tflite 파일 경로


ex) mlp_model 폴더 경로에서 커맨드 창
tflite_convert --saved_model_dir = ./mlp_model --output_file = ./mlp_model_SM_cmd.tflite


*아나콘다 텐서플로*
> conda activate 가상환경명 (가상환경 활성화 시킨 상태로)
```

> HDF5
```
tflite_convert --keras_model_file=h5 파일 경로 --output_file = 생성할 tflite 파일 경로

ex) mlp_model.h5 파일이 있는 위치에서 커맨드 창
tflite_convert --keras_model_file = ./mlp_model.h5 --output_file = ./mlp_model_h5_cmd.tflite
```

* 텐서플로 사이트에서는 커맨드 창을 이용한 변환보다는 파이썬 코드에서의 변환을 권장함.










***
### TIP
* darknet -> 영상 매체 훈련된 모델 사이트