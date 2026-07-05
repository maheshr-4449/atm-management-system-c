# atm-management-system-c
#include <stdio.h>

int main()
{
    int c;
    int a = 5569;      // current PIN
    int b = 4321;      // Account Balance
    int choice;
    int deposit;
    int withdraw;
    int oldPin, newPin, confirmPin;

    printf("~~~~ MAHESH CO-OPERATIVE BANK ~~~~\n");
    printf("1. Check Bank Balance\n");
    printf("2. Deposit\n");
    printf("3. Withdraw\n");
    printf("4. Change Password\n");
    printf("5. Exit\n");

    printf("\nSelect an option: ");
    scanf("%d", &choice);

    switch(choice)
    {
        case 1:
            printf("Enter the 4-digit PIN: ");
            scanf("%d", &c);

            if(a == c)
            {
                printf("Your Account Balance is: %d\n", b);
            }
            else
            {
                printf("Incorrect PIN!\n");
            }
            break;

        case 2:
            printf("Enter the 4-digit PIN: ");
            scanf("%d", &c);

            if(a == c)
            {
                printf("Enter the amount to deposit: ");
                scanf("%d", &deposit);

                b = b + deposit;

                printf("Amount Deposited Successfully.\n");
                printf("Updated Balance: %d\n", b);
            }
            else
            {
                printf("Incorrect PIN!\n");
            }
            break;

        case 3:
            printf("Enter the 4-digit PIN: ");
            scanf("%d", &c);

            if(a == c)
            {
                printf("Enter the amount to withdraw: ");
                scanf("%d", &withdraw);

                if(withdraw > b)
                {
                    printf("Insufficient Funds!\n");
                }
                else
                {
                    b = b - withdraw;

                    printf("Amount Withdrawn Successfully.\n");
                    printf("Updated Balance: %d\n", b);
                }
            }
            else
            {
                printf("Incorrect PIN!\n");
            }
            break;

        case 4:
            printf("Enter Old PIN: ");
            scanf("%d", &oldPin);

            if(oldPin == a)
            {
                printf("Enter New PIN: ");
                scanf("%d", &newPin);

                printf("Confirm New PIN: ");
                scanf("%d", &confirmPin);

                if(newPin == confirmPin)
                {
                    a = newPin;
                    printf("PIN Changed Successfully.\n");
                }
                else
                {
                    printf("PIN confirmation failed.\n");
                }
            }
            else
            {
                printf("Old PIN is Incorrect!\n");
            }
            break;

        case 5:
            printf("\n");
            printf("Thank You for Using Our ATM\n");
            printf("Visit Again\n");
            break;

        default:
            printf("Invalid Choice!\n");
    }

    return 0;
}
