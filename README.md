# fundamentos-c-fiap
Este es mi primer código en lenguaje C, practicando la lógica de la FIAP y el uso del operador ternario."
#include <stdio.h>

int main()
{
    float nota_final, nota1, nota2;

    printf("Entre o valor da nota 1: ");
    scanf("%f", &nota1);

    printf("Entre o valor da nota 2: ");
    scanf("%f", &nota2);

    nota_final = (nota1 > nota2) ? nota1 : nota2;

    printf("A nota maior e: %.2f", nota_final);

    return 0;
}
