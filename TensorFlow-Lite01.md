### 1. 과정

* 텐서플로 라이트
> 안드로이드에 적용시키기 위해 JAVA를 학습해야 함.
```
> HRD 과정
자바 -> 안드로이드

파이썬 -> 머신러닝 -> 딥러닝
```

* 딥러닝 이해
```
> 딥러닝 개념

> 개발환경 구축 -> print 찍어보기

> 모델 학습

> 스마트폰 연동
```



### 2. 개발환경 구축
* 개발환경 구축하는게 제일 중요함

* 안드로이드 설치 및 시스템 환경 변수 설정


* 아나콘다 설치

https://www.anaconda.com/download/success

* VSCode 설치
> VSCode 안에서 python 및 jupyter 설치

* 텐서플로 설치
> CPU only 버전 (GPU가 없음)
```
Anaconda prompt창에서 새로운 가상환경 설치

가상환경명 : tfl , python 버전 = 3.8
> conda create -n tfl python=3.8

> conda activate tfl -> tfl 가상환경 활성화 시킴 (conda env list로 확인하면 *표시)

> pip install tensorflow-cpu -> tensorflow cpu버전 설치
```

* 설치 확인
```
>> python -> 파이썬 접속 후

>> import tensorflow as tf
>> print(tf.__version__)
```



### 3. 텐서플로 라이트 모델 생성

* MNIST 분류 모델 생성















***
### TIP
* 특징점(feature)을 사람이 직접 찾으면 머신러닝, AI가 찾으면 딥러닝

* 피클 (훈련한 모델 파일로 받을 수 있음)