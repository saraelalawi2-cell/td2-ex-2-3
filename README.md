#include <stdio.h>

/* 1. Fonction récursive puissance simple
   Calcule a^i en multipliant a i fois */
int puissance(int a, int i) {

  /* Cas de base : a^0 = 1 */
    if(i == 0)
        return 1;

  /* Appel récursif */
    return a * puissance(a, i - 1);
}

/* 2. Fonction puissance avec exponentiation rapide
   Idée : réduire le nombre de multiplications */
int puissanceRapide(int a, int i) {

  /* Cas de base */
    if(i == 0)
        return 1;

  /* Si i est pair */
    if(i % 2 == 0) {
        int temp = puissanceRapide(a, i / 2);
        return temp * temp;
    }

   /* Si i est impair */
    return a * puissanceRapide(a, i - 1);
}

/* 4. Fonction récursive somme
   Calcule : a^0 + a^1 + ... + a^n */
int somme(int a, int n) {

  /* Cas de base */
    if(n == 0)
        return 1;   // a^0 = 1

  /* Appel récursif */
    return puissance(a, n) + somme(a, n - 1);
}

int main() {
    int a = 2, i = 5, n = 4;

   printf("Puissance simple : %d\n", puissance(a, i));
    printf("Puissance rapide : %d\n", puissanceRapide(a, i));
    printf("Somme : %d\n", somme(a, n));

   return 0;
}
