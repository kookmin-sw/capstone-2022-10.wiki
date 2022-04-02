# 참여자 및 주요 역할
- 박준용
    - 재료 이미지 인식 모델 구현 및 학습
    - 영수증 문자 인식 모델 구현 및 학습

- 강지수
    - 재료 이미지 및 레시피 크롤링
    - 재료 이미지 라벨링

- 이세희
    - Firebase Cloud Functions(or Django) 결과값 반환 서버구현
    - Firebase Hosting(or AWS)

- 공통 역할
    - 인공지능 모델 구현 방안 모색(이원주 팀원 포함)

# How to Start
### 학습환경
- Google Colab
    - YOLO를 학습시키기 위해서는 Darknet을 사용해야하는데 설치 조건이 까다롭기 때문에 공통적인 환경을 사용함.
    - Linux 환경 제공 및 GPU 연산이 가능하다는 장점이 있음.

### 필수 라이브러리 설치

<details>
<summary>  YOLO 설치</summary>
<div markdown="1"> 

* YOLO테스트를 위한 필수 라이브러리 설치
```python
pip install opencv-python
pip install numpy as np
pip install cmake
pip install dlib
```

</div>
</details>

<details>
<summary>Tensorflow 설치</summary>
<div markdown="1"> 

* Tensorflow를 위한 필수 라이브러리 설치
```python
pip install opencv-python
pip install tensorflow
pip install numpy
```

</div>
</details>


<details>
<summary>OCR 설치</summary>
<div markdown="1"> 

* OCR을 위한 필수 라이브러리 설치

```python
sudo apt install tesseract-ocr 

pip install pytesseract
```

</div>
</details>

### 로컬 환경 실행
```shell
# 추후 업로드 예정
```

## Data Modeling Server 구조
```
# 업데이트 필요
...
├── src/
│  ├── api/
│  ├── component/
│  │  ├──header/
│  │  └──navigationBar/
│  ├── hook/
│  ├── router/
│  ├── page/
│  ├── state/
│  ├── App.tsx
│  └── index.tsx
...
```
### 1. 파일 설명 (백업)
 - `classes.txt` : 분류 가능한 재료 목록
 - `capstone_custom.h5` : python tensorflow 버전에서 돌릴 때, 모델의 정답지가 담겨있는 파일. 
 - `model.json` : js에서 돌릴 때 필요한 정답지.