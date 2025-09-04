import java.util.*;
public class calculator{
   public static int add(int a,int b){
    return a+b;

   }
    public static int subtract(int a,int b){
        return a-b;
    }
    public static int division(int a,int b){
        return a/b;
    }
    public static int multipliction(int a,int b){
        return a*b;
    }

    public static void main(String[] args) {
        System.out.println("for add 1,sub 2,div 3,mul 4");
        Scanner input=new Scanner(System.in);
        System.out.println("enter num for operator");
        int n=input.nextInt();
        System.out.println("enter first num");
        int num1=input.nextInt();
        System.out.println("enter second num");


        int num2=input.nextInt();
        if(n==1){
            System.out.println(add(num1,num2));

        }
        else if(n==2){
            System.out.println(subtract(num1,num2));

        }
        else if(n==3){
            System.out.println(division(num1, num2));
        }
        else if(n==4){
            System.out.println(multipliction(num1, num2));
        }
    
    }

}
