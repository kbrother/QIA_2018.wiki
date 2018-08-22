# In Young
1. Image 가 제일 쉬울 것 같으니 이거부터 학습시켜 보자
* 1-1. Code/Image-emotion-recognition-neural-networks-master/emotion_recognition_gpu.py 를 조정해보자
* * 1-1-1. 이미지 구간별 LSTM(CNN), Batch Normalization(CNN), RMSprop/Adam/Adadelta(CNN), Residual block(CNN), Attention(LSTM)
* * 1-1-2. RNN, LSTM 공부
2. 이걸 이용해서 Video 를 frame 별로 잘라서 비디오도 학습 시킬 수 있을 수도
* 2-1. 1 에서 학습시킨(pre-trained) 넷을 이용해서 RNN을 구성하고 Video에 적용시켜 볼까 ( Y = p(WX+W'Y+b) ). W' 만 랜덤 초기화 시키고
***
# TODO
1. png_to_numpy.py N-frame#-48-48 맞춰서 수정하기
2. LSTM 우리 코드에 맞춰 수정
3. Evaluation code 만들기 (라벨 비교해서 성능 퍼센티지 얼마나 되는지)
***
# What I've done
## 8/18 Sat
1. connect to jupyter notebook remotely
2. MNIST toy code(linear, logistic, CNN) training, testing
3. utilize GPU

## 8/19 Sun
1. kaggle (data downloading) tutorial
2. Constructing a neural net architecture with data downloaded from the kaggle

## 8/20 Mon
1. png_to_numpy.py, imageio_read_mp4.py, read_mp4.py: performance improving
2. lstm_test.py: linear regression/logistic regression/CNN training, testing, accuracy computing
3. lstm_load_test.py, lstm_test.py: model loading, model storing, tensor board

## 8/21 Tue
1. png_to_numpy.py
1. lstm_test.py, lstm_plot_test.py: CNN reconstructing(28x28 to 48x48), baseline Alexnet training, testing, refactoring(tflearn optimizer, regularization, weigth initialization, bias term, bias initialization, uniform scaling initialization, trucated normal initialization).
2. lstm_plot_test.py: emotion matrix plotting, tensor board,