#include <stdio.h>:

int main() 
{
    int carta jogador1, carta jogador 2;
    printf("super trunfo-batalha de força\n");
    printf("jogador1,valor da carta:95\n");
    printf("jogador2,valor da carta:85\n");
    scanf("%d", &carta_jogador1);
    printf("jogador2,valor da carta:85\n");
    scanf("%d", &carta_jogador2);
    // impressao das cartas
    printf("\n---cartas reveladas");
    printf("jogador1,valor da carta,%d\n", carta_jogador1);
    printf("jogador2,valor da carta,%d\n", carta_jogador2);
    // comparação e resultado
    if (carta_jogador1 > carta_jogador2)
    {
        printf("jogador1 venceu!\n");
    }
    else if (carta_jogador1 < carta_jogador2)
    {
        printf("jogador2 venceu!\n");
    }
    else
    {
        printf("empate!\n");
        return;
    }
