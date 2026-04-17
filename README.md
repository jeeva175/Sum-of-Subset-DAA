# Sum-of-Subset-DAA
Mini project 
import java.util.*;

public class SumOfSubsets {

    static int n;                // number of elements
    static int target;           // target sum
    static int[] weights;        // input numbers
    static boolean[] include;    // to track subset

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        System.out.println("Enter number of elements (12):");
        n = sc.nextInt();

        weights = new int[n];
        include = new boolean[n];

        System.out.println("Enter the elements:");
        for (int i = 0; i < n; i++) {
            weights[i] = sc.nextInt();
        }

        System.out.println("Enter target sum:");
        target = sc.nextInt();

        System.out.println("\nSubsets that sum to " + target + ":");

        backtrack(0, 0);

        sc.close();
    }

    static void backtrack(int i, int currentSum) {

        // If target reached → print subset
        if (currentSum == target) {
            printSubset();
            return;
        }

        // If out of bounds or sum exceeded → stop
        if (i >= n || currentSum > target) {
            return;
        }

        // Include current element
        include[i] = true;
        backtrack(i + 1, currentSum + weights[i]);

        // Exclude current element
        include[i] = false;
        backtrack(i + 1, currentSum);
    }

    static void printSubset() {
        System.out.print("{ ");
        for (int i = 0; i < n; i++) {
            if (include[i]) {
                System.out.print(weights[i] + " ");
            }
        }
        System.out.println("}");
    }
}
