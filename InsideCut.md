잘려진 단면의 내부를 채우는 과정이다.  
원리는 간단하다.  
1. 단면 위에 존재하는 모든 정점의 중간지점을 구한다.  
2. 그 점을 정점들과 이어서 submesh로 채운다.  
  
그림으로 표현하면 이렇다.  
![](https://postfiles.pstatic.net/MjAyMTAxMjlfNjQg/MDAxNjExODkzMzgyMzI2.Gs-mgCEOAcbXSwBIFT2W_3fqUWnK6JghqWdbRvePmnog.XQvnvqpw72dXWQM0hnVbaTscQJC9PLIalK0IgVZ_lFgg.PNG.shol9570/image.png?type=w966)  
원리는 간단하나 구현은 쉽지 않다.  
  
문제1.  
단면위에 존재하는 정점들을 어떻게 구할 것인가?  
문제2.  
정점을 구한후, 어떤 식으로 그려낼 것 인가?  
  
문제1. 단면위에 존재하는 정점들
==========================
단면 위에 존재하는 정점들으