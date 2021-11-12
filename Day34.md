# 20211111 목 회의록

- 데이터 제작

  - RE 클래스 정의 ([별첨](https://github.com/iamtrueline/Boostcamp_AI_Tech_Note/blob/main/files/%EB%B2%94%EB%B8%94%EB%B9%84_RE%20%EA%B4%80%EA%B3%84%20%ED%81%B4%EB%9E%98%EC%8A%A4%20map.xlsx))

    - 1 	관계_없음 	no_relation     	(*, *)  	관계를 유추할 수 없음. 정의된 클래스 중 하나로 분류할 수 없음
    - 2 	단체:창립일	org:founded     	(ORG, DAT)	Object는 Subject의 창립일/출시일
    - 3 	단체:창립자	org:founded_by  	(ORG, PER/ORG)	Object는 Subject의 창립자/제작자
    - 4 	단체:제작 	org:production  	(ORG, POH)	Object는 Subject가 제작한 것
    - 5 	인물:소속단체	per:employee_of 	(PER, LOC/ORG)	Object는 Subject가 근무하는 기관
    - 6 	인물:별칭 	per:alternate_names	(PER, PER)	Object는 Subject의 또다른 이름
    - 7 	인물:가족 	per:family      	(PER, PER)	Object는 Subject의 가족
    - 8 	인물:동료 	per:colleagues  	(PER, PER)	Object는 Subject의 동료
    - 9 	인물:적   	per:enemy       	(PER, PER)	Object는 Subject의 적
    - 10	인물:거주지	per:place_of_residence	(PER, LOC)	Object는 Subject가 거주하는 지역 (시 이하 관할구역)

  - 태스크 가이드 라인 파일 공유 ([링크](https://docs.google.com/document/d/1z3L9YM9bOXHuuXxmj87ObzhZ60ZlTsVGM6LwtdlRNbY/edit?usp=sharing))
  - tagtog type rule 정의 (ex. SBJ-ORG-founded <-> OBJ-DAT-founded, SBJ-PER-enemy <-> OBJ-PER-enemy)

- 일정

  - 멘토링 : 11/12 (금) 오후 3시
  - 이력서 피드백 : 11/15 (월)