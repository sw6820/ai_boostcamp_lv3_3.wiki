# 20210928 회의록

## 질답

- 민지 : [KLUE 2강 실습 코드] syntex error 재등장. -> 다른 방법으로 해결.
- 진선 : [KLUE S_Misson 1] EDA 마지막에 plt.cla() 왜 넣는건지?

  - 원지 : 메모리 관리 차원에서 닫는 것.

- 나영 : [대화 요약 경진대회] 베이스라인 에러 -> 확인중.
- 다인 : [KLUE 3강] 엔티티 태그 부착 후 학습 시 성능이 좋아졌다는 내용을 따라 우리 베이스 라인에도 태그 레이어를 추가하면 좋을까? -> 실행 요.
- 나영 : [KLUE 3강 실습 코드] 토큰을 추가하는데 왜 vocab size가 동일한가?

  - 진선 : layer 사이즈를 늘려야 추가 vocab 적용.
  - 다인 : vocab 사이즈는 add tokens는 제외하고 출력한다는 주석 있음. 추가 참조 - https://huggingface.co/transformers/main_classes/tokenizer.html#transformers.PreTrainedTokenizerFast.vocab_size

## 공유

- 다인 : 대회 데이터 EDA 데이터 브리핑 & 논문 공유 https://arxiv.org/pdf/2105.09680.pdf

## 일정

- 알고리즘 스터디 : 매주 수요일 8시 30분으로 일정 변경