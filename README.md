# ATMmanagementsystem
The ATM System Project in C is a console-based application designed to simulate the core functionalities of a real-world automated teller machine. This menu-driven program allows users to perform basic banking operations like secure PIN authentication, cash withdrawal, fund deposit, and balance inquiries.

\\AASIYA MOMIN
\\Computer SCience 1st year student
#include<stdio.h>
int main()
{
    int pin, ch;
    float balance=10000, withdraw, deposite;
    printf("\nEnter your PIN:");
    scanf("%d", &pin);
    printf("Choose 1.Withdraw\n 2.Deposite\n 3.Balance\n 4.Exit\n");
    printf("\nChoose any one:");
    scanf("%d", &ch);
    switch(ch)
    {
      case 1:
      printf("Enter your amount for withdraw:\n");
      scanf("%f", &withdraw);
      if(withdraw>10000)
      {
        printf("\nAmount is invalid.");
      }
      else {
        printf("\nCollect your amount.");
      }
      break;
      case 2:
        printf("\nEnter amount to deposite: ");
        if (scanf("%f", &deposite) != 1) break;
        if (deposite <= 0.0f)
        {
          printf("Amount is invalid.\n");
        }
        else
        {
          balance = balance + deposite;
          printf("Amount deposited. Current balance: %.2f\n", balance);
        }
        break;
      case 3:
      printf("\nYour balance is %.2f\n", balance);
      break;
      case 4:
      printf("Exiting from the account. Thnak you for visiting.");
      break;
      default:
      printf("Invalid choice.");
        break;
    }

    return 0;
}
