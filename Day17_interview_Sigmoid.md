# 2021.10.19(화) 면접 스터디 기록

## Sigmoid 관련 사전 조사
- 매일 면접 스터디 시간 전에 미리 올리도록 한다.
- [Link](https://github.com/bumblebe2/interview/blob/main/VoyagerX/team_interview.md) 

## Sigmoid
- 답변자: 다인님
- 도움: 원지님, 진선님
- Q. Sigmoid란? 
  - 오른쪽으로는 1로 수렴하고 왼쪽으로는 0으로 수렴한다. 
  - x가 0보다 크면 0이상, 0보다 작으면 0이었던 계단 함수의 단점을 보완한 것으로, 어느 점에서든 연속과 미분이 가능하다. 
  - 그 덕분에 0과 1 binary classification 문제에서 activation function과 loss function으로 많이 쓰인다.
- Q. 그런데 지금은 왜 잘 안 쓰나요?
  - sigmoid를 loss, cost로 쓸 경우에는 결국에는 결과값이 0과 1 사이에만 나타나기 때문에
vanishing gradient 효과가 나타나게 된다. 너무 결과값이 작기 때문에 결국 gradient에서 0으로 수렴하게 되어 학습이 잘 되지 않는 문제가 생기게 된다.
  - 출력층에는 잘 쓰지만 은닉층에는 잘 쓰지 않는다.
- Q. 왜 0으로 수렴하나요?
  - 결과값이 0~1이라서 그런 것으로 알고 있습니다.
  - 만약에 곱해주는 경우가 되면은 소수점 숫자를 계속 곱하니까 0하고 1 사이의 값을 계속 곱해서 그런 것이다.
- Q. Sigmoid의 단점
  - 일단 exp 함수를 계산하는것니까 computational problem (많은 자원 소모) 가 있다.
  - 그리고 python에서도 pow 계산해보면은 분할 정복이 훨씬 빠르듯이 리소스가 많이 증가한다
  - 항상 positive 값이 나오기 때문에 음수 값을 표현할 수가 없다.

- Q. Sigmoid의 장점
  - 모든 지점에서 연속으로 미분이 가능하다.
  - 0과 1로 clear prediction할 수 있다.
  - Normalization functions 중 되게 좋은 function이다.
  - 수렴하는 동안 Relu같은 경우는 Smooth하지 않아서 변하는 점에서 미분이 안 되는데, sigmoid에서는 gradient가 연속적이라 미분이 가능하다.
  - Activation 값이 exploding하지 않는다.
- Q. Sigmoid의 특징
  - (0, 1/2)에서 기울기가 제일 크고 그래서 모든 점에서 음이 아닌 미분 값을 가진다.

