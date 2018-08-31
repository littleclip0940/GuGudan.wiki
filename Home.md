## 메소드 이용해 구구단 짜기

자바 다시 처음하려니까 문법이 은근 헷갈리네

아래는 나의 코드, 그리고 에러

***
public class GuGudan {
	
	
	int[][] array=new int[8][9];
	int result;
	
	
	int mul_result(int i,int j) {
		
		int z=(i+2)*(j+1);
		return z;		
		
	}
	
	
	
	public static void main(String[] args) {
		// TODO Auto-generated method stub
		// 2~9, 1~9
		
		
		for(int i=0; i<8; i++) {  //8
				
		
			for(int j=0; j<9; j++) {  //9
				
			
			array[i][j]=mul_result(i,j);		
			System.out.println(array[i][j]);
				
			}
			
			System.out.println("\n");
			
		
		}
		
		

}
}
***

