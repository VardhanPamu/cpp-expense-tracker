# cpp-expense-tracker
This tracker is for daily expenses


#include <iostream>
#include <string>
using namespace std;

int main() {

    string category[100];
    float amount[100];

    int count = 0;
    int choice;
    float budget;

    cout << "===== PERSONAL EXPENSE TRACKER =====\n";

    cout << "Enter your monthly budget: Rs. ";
    cin >> budget;

    do {

        cout << "\n===== MENU =====\n";
        cout << "1. Add Expense\n";
        cout << "2. View Expenses\n";
        cout << "3. Total Expenses\n";
        cout << "4. Check Remaining Budget\n";
        cout << "5. Exit\n";

        cout << "\nEnter your choice: ";
        cin >> choice;

        switch(choice) {

            case 1:

                if(count >= 100) {
                    cout << "Expense limit reached!\n";
                    break;
                }

                cout << "Enter expense category: ";
                cin >> category[count];

                cout << "Enter amount: Rs. ";
                cin >> amount[count];

                if(amount[count] <= 0) {
                    cout << "Invalid amount!\n";
                    break;
                }

                count++;

                cout << "Expense added successfully!\n";

                break;

            case 2:

                cout << "\n===== EXPENSE HISTORY =====\n";

                if(count == 0) {
                    cout << "No expenses recorded.\n";
                }

                for(int i = 0; i < count; i++) {

                    cout << i + 1 << ". "
                         << category[i]
                         << " - Rs. "
                         << amount[i] << endl;
                }

                break;

            case 3: {

                float total = 0;

                for(int i = 0; i < count; i++) {
                    total += amount[i];
                }

                cout << "Total Expenses: Rs. "
                     << total << endl;

                break;
            }

            case 4: {

                float total = 0;

                for(int i = 0; i < count; i++) {
                    total += amount[i];
                }

                cout << "Monthly Budget: Rs. "
                     << budget << endl;

                cout << "Spent: Rs. "
                     << total << endl;

                cout << "Remaining: Rs. "
                     << budget - total << endl;

                break;
            }

            case 5:

                cout << "Thank you for using Expense Tracker!\n";
                break;

            default:

                cout << "Invalid choice! Try again.\n";
        }

    } while(choice != 5);

    return 0;
}
