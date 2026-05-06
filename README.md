Experiment 14: Global Data Flow Analysis
Aim:
To implement global data flow analysis.
Code
#include <stdio.h>
int main() {
 int n,i;
 int gen[10], kill[10];
 printf("Enter number of statements: ");
 scanf("%d",&n);
 for(i=0;i<n;i++) {
  printf("Enter gen and kill values: ");
scanf("%d%d",&gen[i],&kill[i]);
 }
 printf("\nData Flow Analysis:\n");
 for(i=0;i<n;i++)
 printf("Stmt %d: GEN=%d KILL=%d\n", i, gen[i], kill[i]);
 return 0;
}
