package p1;

import java.util.Arrays;
import java.util.Scanner;

public class MultiArr {
	
	
	public static void main(String[] args) {
		
		Scanner scanner = new Scanner(System.in);
		
		System.out.println("찾는 숫자는?");
		
		int answer = scanner.nextInt();
		
		
		int[][] arr = new int[100][];

		for (int i = 0; i < arr.length; i++) {
			
			arr[i] = new int[i+1];
		}
		
		int value = 0;
		
		for (int[] is : arr) {
		for (int i = 0; i < is.length; i++) {
			is[i] = ++value;
		}
}
			//System.out.println(Arrays.toString(arr[arr.length -1]));
			long start = System.currentTimeMillis();
			
			int floor = arr.length -1 ;
			
			for (; floor>= 0; floor--) {
				int [] inner = arr[floor];
				int temp = inner[0];
				
				System.out.println(temp);
				
				if(temp <= answer) {
					break;
				}
			}
				long end = System.currentTimeMillis();
				
				System.out.println("=================================" );
				System.out.format("정답은 %d 층에 살아\n", arr.length - (floor));
				System.out.println(end - start);
			
	}

}
