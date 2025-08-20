# student_grade_calculation
a simple java program to calculate average percentage, and grades of students
package percentage;
import java.util.Scanner;
public class percentage {
public static void main(String[] args) {
	Scanner input=new Scanner(System.in);
	System.out.println("enter marks:");
	int java=input.nextInt();
	int c=input.nextInt();
	int coa=input.nextInt();
	int sum=java+c+coa;
	float avgper=(sum/3);
			System.out.println("avg:"+avgper);
			String grade;
			if(avgper>=90)
		grade="A";
			else if(avgper>=80)
				grade="B";
			else if(avgper>=70)
				grade="C";
			else if(avgper>=60)
				grade="D";
			else
				grade="fail";
System.out.println("grade:"+grade);
}
}
