#  NLP를 이용한 개인취향 음식점 추천 서비스

## 프로젝트 개요
맛집을 넘어 내 취향에 꼭 맞는 음식을 찾는다.

기존의 검색 포털과 많은 요식업 플랫폼의 등장으로 고객은 언제 어디서나 쉽게 맛집 검색이 가능하게 되었다. 하지만 기존의 정보는 단순히 많은 사람들이 추천하거나 광고에 따른 정보만을 제공할 뿐 사용자 개개인의 세세한 니즈를 반영하지 못한다는 한계가 있다.

따라서 본 프로젝트는 사용자의 선호조건을 바탕으로 한 음식점 추천을 목표로, 기존의 키워드 검색기반 서비스와는 달리 취향과 선호를 포함하는 문장기반의 검색 서비스를 제공한다. 이를 통해 고객의 정확한 니즈를 반영한 음식점 추천뿐만 아니라 유사한 특징을 가진 업체를 함께 제안해줌으로써 사용자의 만족도와 선택의 폭도 고려하였다. 

프로젝트에서는 단어 임베딩, 형태소 분석, 유사도 파악 알고리즘 등 NLP분야의 여러 기법들을 이용한다. 특히 Attention Mechanism을 기반으로 등록된 리뷰에 포함된 단어들의 유사도를 파악해, 사용자들의 니즈를 찾고 이를 원하는 새로운 사용자에게 정확하게 추천하는 것이 서비스의 핵심이다.

본 서비스를 통해 넘쳐나는 비슷한 맛집 정보에 지친 사용자들, 그리고 바삭한 감자튀김과 두툼한 고기를 사랑하는 개인의 취향과 선호가 존중받기를 바란다.

## 기능명세
1. 검색
* 사용자의 쿼리를 문장형식으로 웹사이트의 검색창에 입력한다.
  > 입력 예시: 바삭바삭한 감자튀김 맛집
* 검색 버튼을 클릭한다.

2. 추천
* 검색창에 입력된 문장에서 키워드를 추출해 가장 유사한 결과를 학습한다.
* 학습한 결과를 통해 유사도가 높은 순으로 다수의 음식점을 추천한다.

3. 결과 출력
* 유사도 순으로 음식점을 정렬하여 보여준다.
* 추천된 음식점을 대표하는 키워드와 상호명, 주소, 연락처 등의 정보가 제공된다.

## 추진일정
![추진일정](https://user-images.githubusercontent.com/71132966/110261871-30f4d980-7ff5-11eb-809d-2bd58eb98902.png)

## 참고자료
1. Airflow
* [https://airflow.apache.org/docs/apache-airflow/stable/tutorial.html](https://airflow.apache.org/docs/apache-airflow/stable/tutorial.html)
2. 단어 임베딩(Word Embedding)
* [https://www.aclweb.org/anthology/P14-1146.pdf](https://www.aclweb.org/anthology/P14-1146.pdf)
* [https://www.aclweb.org/anthology/N15-1104.pdf](https://www.aclweb.org/anthology/N15-1104.pdf)

3. Attention Mechanism
* [https://arxiv.org/pdf/1706.03762.pdf](https://arxiv.org/pdf/1706.03762.pdf)
4. BERT
* [https://arxiv.org/pdf/1810.04805.pdf](https://arxiv.org/pdf/1810.04805.pdf)
* [https://github.com/codertimo/BERT-pytorch](https://github.com/codertimo/BERT-pytorch)
* [https://arxiv.org/pdf/1903.10318.pdf](https://arxiv.org/pdf/1903.10318.pdf)
5. GPT3
* [https://arxiv.org/pdf/2005.14165.pdf](https://arxiv.org/pdf/2005.14165.pdf)