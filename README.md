# Factorial-
Write a function to calculate the factorial of a given number iteratively.  Input: 5 Output: 120

int factorialIterative(int n) {
    
    int result = 1;
    for (int i = 2; i <= n; i++) {
        result *= i;
    }
    return result;
}
