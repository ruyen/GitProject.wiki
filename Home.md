Welcome to the GitProject wiki!  


[목적]
 - 외부에서 획득 가능한 데이터(주가 데이터)를 기반으로 다양한 기본 분석 방법들을 적용해보자  
  
[파일 설명]
 - Stock prediction model: 주식 예측을 위한 파이썬-쥬피터 노트북 
 - all_stocks5yr.csv: 5년치 S&P500에 대한 지수 정보  


-현재 코드에서 tf.transpose(inputs[1,0,2]) 해보기

메트릭스변환 의미며 숫자는 행렬의 순서 0,1,2 요소를의미함 즉 기존이 0 *1*2 행렬이라면 1*0*2순서로 바꿔줌