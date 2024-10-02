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






***
### TIP