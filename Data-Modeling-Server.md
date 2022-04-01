# 참여자 및 주요 역할
- 박준용
- 이세희
- 공통 역할
# How to Start

### 패키지 설치
```shell
pip install opencv-python
pip install tensorflow
pip install numpy
```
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