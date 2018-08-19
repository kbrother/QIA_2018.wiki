# In Young
1. Image 가 제일 쉬울 것 같으니 이거부터 학습시켜 보자
* 1-1. Code/Image-emotion-recognition-neural-networks-master/emotion_recognition_gpu.py 를 조정해보자
* * 1-1-1. 이미지 구간별 LSTM(CNN), Batch Normalization(CNN), RMSprop/Adam/Adadelta(CNN), Residual block(CNN), Attention(LSTM)
* * 1-1-2. RNN, LSTM 공부
2. 이걸 이용해서 Video 를 frame 별로 잘라서 비디오도 학습 시킬 수 있을 수도
* 2-1. 1 에서 학습시킨(pre-trained) 넷을 이용해서 RNN을 구성하고 Video에 적용시켜 볼까 ( Y = p(WX+W'Y+b) ). W' 만 랜덤 초기화 시키고