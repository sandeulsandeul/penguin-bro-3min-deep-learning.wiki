Welcome to the penguin-bro-3min-deep-learning wiki!


# torchvision Transforms 에서 자주 사용되는 기능 
1. ToTensor 이미지를 파이토치 텐서로 변환
2. Resize 이미지 크기 조정
3. Normalize 주어진 평균과 표준편차를 이용하여 정규화
4. RandomHorizontalFlip 무작위로 이미지의 오른쪼고가 왼쪽을 뒤집는 기능
5. RandomCrop  이미지를 무작위로 자르는 기능 

# DataLoader
torchvision.datasets 으로 생성된 객체는 
파이토치 내부 클래스 'torch.utils.data.Dataset'을 상속
따라서, 파이토치의 'DataLoader' 즉, 데이터셋을 로딩하는 클래스에 넣어 바로 사용가능
DataLoader는 데이터 셋을 배치라는 작은 단위로 쪼개서
반복 학습 시에 데이터를 공급하는 클래스 
batch_size = 16  이면 반복마다 이미지 16개씩 읽는다. 
컴퓨터의 메모리 공간에 여유가 있다면 더 크게 해도 되고, 여유가 없을 경우 적게 해도 괜찮다.

#iter() 함수 
iterator는 여러개의 요소를 가지는 컨테이너(리스트, 튜플, 셋, 사전, 문자열)에서 각 요소를 하나씩 꺼내 어떤 처리를 수행할 수 있게 하는 객체 
>>> it = iter([1, 2, 3])
>>> next(it) 
1
>>> next(it) 
2

# Fashion MNIST 데이터셋
이미지의 데이터 셋은 가로, 세로, 색사응로 구성된 3차원 ㅐㅇ렬 
가로 = 픽셀 수 (0~255) 
세로 = 픽셀 수 (0~255)
색상값 ( 흑백이면 1가지 숫자로 표현 ) (0~255)

Fashion MNIST에서 이미지의 크기는 28*28, 색상 채널은 흑백 1가지 
그러므로 입력 X의 특징값 총개수는  28*28*1개, 784개 입니다. 