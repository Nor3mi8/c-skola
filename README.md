#include <stdio.h>

int sum(int number1, int number2)
{
    return number1 + number2;
}

int soucetLichych()
{
    int soucet = 0;
    for (int i = 0; i <= 100; i++)
    {
        if (i % 2 != 0) // znamema že i nesmi rovnat 0
	
        {
            soucet += i;
        }
    }
    return soucet;
}

int main()
{
    printf("Součet dvou čísel je: %d\n", sum(2, 3));
    printf("Součet všech lichých čísel od 0 do 100 je: %d\n", soucetLichych());
    return 0;
}
