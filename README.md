
#include <stdio.h>

int main() {
    int m1, m2, m3, m4, m5;
    int total;
    float average;

    printf("Enter 5 subject marks: ");
    scanf("%d %d %d %d %d",
          &m1, &m2, &m3, &m4, &m5);

    total = m1 + m2 + m3 + m4 + m5;
    average = total / 5.0;

    printf("Total = %d\n", total);
    printf("Average = %.2f\n", average);

    return 0;
}

