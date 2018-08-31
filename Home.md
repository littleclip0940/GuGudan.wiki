## 메소드 이용해 구구단 짜기

자바 다시 처음하려니까 문법이 은근 헷갈리네

> 아래는 중복이 심한 기존 코드 (2*1~2*9 부터 9*1~9*9 까지 출력) 를 메소드 이용해서 내가 고친 것 (안돌아감)



***
public class GuGudan {
	
	
	public void calculate (int num) {
		
		int[] result=new int[9];
		
		for(int i=0; i<result.length; i++) {
			
			result[i]=num*(i+1);
			**System.out.println(result[i]);**
			
		}
		
	}
	
	
	public static void main(String args[]) {
		
		for(int i=2; i<10; i++) {
                calculate(i);		
	
	}
			

}
}


///나의 문제점

-2단,3단,...까지 다 고려해서 2차원 배열로 선언했고 그 안에 구구단 곱셈결과를 넣어주려고 했다.
-저 위의 코드가 왜 안되는지 모르겠고, **System.out.println(result[i]);** 이 부분을 왜 강사는
int[]로 전달해서 void print(..) 함수안에 따로 넣었는지 모르겠음! 

///에러 메시지

Exception in thread "main" java.lang.Error: Unresolved compilation problem: 
	Cannot make a static reference to the non-static method calculate(int) from the type GuGudan

	at GuGudan.main(GuGudan.java:25)


***


-----------------------------------------------------------------------------------------------------------

> 강사님 코드


public class GuGudan{


//(1)
public static **int[]** calculate(int times){

int[] result=new int[9];

for(int i=0; i<result.length; i++){

result[i]=times*(i+1);
}

**return result[i];**
}



//(2)
public void print(**int[] result**){

for(int i=0; i<result.length; i++){
System.out.println(result[i]);
}
}


public static void main(String args[]){

for(int i=2; i<10; i++){

int[] result=calculate(i);
print(result);

}
}















for(int i=0; i<result.length; i++){



}


}



--------------------------------------------------------------------

> 이곳에 질문했음

https://kin.naver.com/qna/detail.nhn?d1id=1&dirId=1040201&docId=309055547










