public class FactorialCalculator {
   // Method to calculate factorial using a for loop
   public static long factorial(int n) {
       if (n < 0) {
           throw new IllegalArgumentException("Number must be non-negative");
       }
       long result = 1;
       for (int i = 2; i <= n; i++) {
           result *= i; // multiply result by current number
       }
       return result;
   }
   public static void main(String[] args) {
       int num = 5;
       System.out.println("Factorial of " + num + " is " + factorial(num));
   }
}# new-project
