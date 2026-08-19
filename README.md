# Hotel-management-mini-project-in-C-
#include <iostream>   //input output header(common objects:cin,cout)
#include <fstream>    //used for reading and writing for file
#include <sstream>    //for converting strings into streams
#include <iomanip>    //for formatting output in a structured way
#include <string>     //used to store and manipulate text data that is stored as strings
#include <vector>     //to include the vector container for dynamic array
using namespace std;  //used to avoid name conflicts

//constants
const float GST = 0.05;   //the value of GST cant be modified

//base class person
class Person
{
public:
    string name, phone;  //basic information about person

    Person() //constructor
    {
        name = "Unknown";
        phone = "0000";
    }

    ~Person() //destructor
    {

    }
};

//customer class(derived from person class)
class Customer : public Person
{
public:
    string id, email, roomNo, type, ac;
    int days, people;
    string checkin, checkout;
    int food, price, wifi;
    int foodCost;
    float totalBill;

    Customer()
    {
        days = 0;
        people = 0;
        wifi = 0;
        food = 0;
        price = 0;
    }

    // Friend function
    friend float generateBill(Customer c, int foodcost);
};

// ===================== SAVE CUSTOMER (HUMAN READABLE) =====================
void saveCustomer(Customer c)
{
    ofstream out("customers.txt", ios::app);

    // Each customer saved as a labeled block
    out << "--------------------------------------------------\n";
    out << "ID        : " << c.id       << "\n";
    out << "Name      : " << c.name     << "\n";
    out << "Phone     : " << c.phone    << "\n";
    out << "Email     : " << c.email    << "\n";
    out << "Room      : " << c.roomNo   << "\n";
    out << "Type      : " << c.type     << "\n";
    out << "AC        : " << c.ac       << "\n";
    out << "People    : " << c.people   << "\n";
    out << "Days      : " << c.days     << "\n";
    out << "Check-In  : " << c.checkin  << "\n";
    out << "Check-Out : " << c.checkout << "\n";
    out << "Food      : " << (c.food == 1 ? "Room Service" : (c.food == 2 ? "Restaurant" : "No Food")) << "\n";
    out << "WiFi      : " << (c.wifi == 0 ? "Free (AC Room)" : "Rs.100/day") << "\n";
    out << "FoodCost  : Rs." << c.foodCost   << "\n";
    out << "TotalBill : Rs." << c.totalBill  << "\n";
    out << "--------------------------------------------------\n\n";

    out.close();
}

vector<Customer> loadAllCustomers()
{
    vector<Customer> list;
    ifstream file("customers.txt");
    string line;
    Customer temp;
    bool inRecord = false;

    while (getline(file, line))
    {
        // A new block starts with "---"
        if (line.substr(0, 3) == "---")
        {
            if (inRecord && temp.id != "")
            {
                list.push_back(temp);
                temp = Customer();  // reset
            }
            inRecord = true;
            continue;
        }

        if (!inRecord) continue;

        // Parse "Key      : Value"
        size_t pos = line.find(" : ");
        if (pos == string::npos) continue;

        string key = line.substr(0, pos);
        string val = line.substr(pos + 3);

        // Trim trailing spaces from key
        size_t end = key.find_last_not_of(' ');
        if (end != string::npos) key = key.substr(0, end + 1);

        if      (key == "ID")        temp.id       = val;
        else if (key == "Name")      temp.name     = val;
        else if (key == "Phone")     temp.phone    = val;
        else if (key == "Email")     temp.email    = val;
        else if (key == "Room")      temp.roomNo   = val;
        else if (key == "Type")      temp.type     = val;
        else if (key == "AC")        temp.ac       = val;
        else if (key == "People")    temp.people   = stoi(val);
        else if (key == "Days")      temp.days     = stoi(val);
        else if (key == "Check-In")  temp.checkin  = val;
        else if (key == "Check-Out") temp.checkout = val;
        else if (key == "Food")      temp.food     = (val == "Room Service" ? 1 : (val == "Restaurant" ? 2 : 3));
        else if (key == "WiFi")      temp.wifi     = (val.find("Free") != string::npos ? 0 : 100);
        else if (key == "FoodCost")  { temp.foodCost  = stoi(val.substr(3)); }  // skip "Rs."
        else if (key == "TotalBill") { temp.totalBill = stof(val.substr(3)); }  // skip "Rs."
    }

    // Push last record if file didn't end with blank line
    if (inRecord && temp.id != "")
        list.push_back(temp);

    file.close();
    return list;
}
// -------- 10-DIGIT PHONE VALIDATION --------
// Checks that phone is exactly 10 digits and all numeric
bool isValidPhone(string phone)
{
    if (phone.length() != 10)
        return false;
    for (int i = 0; i < 10; i++)
    {
        if (!isdigit(phone[i]))
            return false;
    }
    return true;
}

//rooms table
void showRooms()
{
    ifstream file("rooms.txt");
    string line;

    cout << "-------------------AVAILABLE ROOMS--------------\n";
    cout << "\n+-------------------------------------------------+\n";
    cout << left << setw(10) << "Room"
         << setw(10) << "Type"
         << setw(10) << "AC"
         << setw(10) << "Price"
         << setw(10) << "Status" << endl;
    cout << "+-------------------------------------------------+\n";

    while (getline(file, line))
    {
        stringstream ss(line);
        string room, type, ac, price, status;

        getline(ss, room, '|');
        getline(ss, type, '|');
        getline(ss, ac, '|');
        getline(ss, price, '|');
        getline(ss, status, '|');

        cout << left
             << setw(10) << room
             << setw(10) << type
             << setw(10) << ac
             << setw(10) << price
             << setw(10) << (status == "0" ? "Free" : "Booked")
             << endl;
    }
    file.close();
}

//to avoid duplicate customer IDs
bool IsExists(string id)
{
    ifstream file("customers.txt");
    string line;

    while (getline(file, line))
    {
        // Skip the header line
        if (line.find("ID:") == 0) continue;

        stringstream ss(line);
        string fileID;
        getline(ss, fileID, '|');

        if (fileID == id)
            return true;
    }
    return false;
}

//Update room for both room booking and checkout
void updateRoom(string selectedRoom, string newStatus)
{
    ifstream file("rooms.txt");
    ofstream temp("temp.txt");
    string line;

    while (getline(file, line))
    {
        stringstream ss(line);
        string room, type, ac, price, status;

        getline(ss, room, '|');
        getline(ss, type, '|');
        getline(ss, ac, '|');
        getline(ss, price, '|');
        getline(ss, status, '|');

        if (room == selectedRoom)
            temp << room << "|" << type << "|" << ac << "|" << price << "|" << newStatus << "\n";
        else
            temp << line << endl;
    }

    file.close();
    temp.close();
    remove("rooms.txt");
    rename("temp.txt", "rooms.txt");
}

//calculating food bill
int calculateFoodBill(int &foodType, int days)
{
    int total = 0;
    int choice, qty;

    cout << "\nFood Option:\n1. Room Service\n2. Restaurant\n3. No Food\nChoice: ";
    cin >> foodType;

    if (foodType == 3)
        return 0;

    cout << "\n+------(Yummy!) PURE VEG MENU (Yummy!)------+\n";
    cout << "1. Idli(20)\n2. Dosa(50)\n3. Poori(60)\n4. Upma(40)\n5. Ghee roast(130)\n";
    cout << "6. Veg Meals(120)\n7. Paneer(150)\n8. Aloo dum Biryani(180)\n";
    cout << "9. Fried Rice(140)\n10. Samosa(30)\n11. Ice cream(30)\n12. Cake(25)\n";
    cout << "13. Desert(30)\n14. Veg Manchurian(120)\n15. Corn Masala(80)\n";
    cout << "16. Momos(150)\n17. Chinese noodles(100)\n18. Paneer roll(70)\n";   // Fixed \18 bug
    cout << "19. Cool drink(40)\n20. Smoothie(30)\n";
    cout << "+--------------------------------------------+\n";

    char more = 'y';

    while (more == 'y' || more == 'Y')
    {
        cout << "\nEnter item number: ";
        cin >> choice;

        cout << "Enter quantity: ";
        cin >> qty;

        int price = 0;

        switch (choice)
        {
        case 1:  price = 20;  break;
        case 2:  price = 50;  break;
        case 3:  price = 60;  break;
        case 4:  price = 40;  break;
        case 5:  price = 130; break;
        case 6:  price = 120; break;
        case 7:  price = 150; break;
        case 8:  price = 180; break;
        case 9:  price = 140; break;
        case 10: price = 30;  break;
        case 11: price = 30;  break;
        case 12: price = 25;  break;
        case 13: price = 30;  break;
        case 14: price = 120; break;
        case 15: price = 80;  break;
        case 16: price = 150; break;
        case 17: price = 100; break;
        case 18: price = 70;  break;
        case 19: price = 40;  break;
        case 20: price = 30;  break;
        default:
            cout << "Invalid item!\n";
            continue;
        }

        total += price * qty;

        cout << "Add more items? (y/n): ";
        cin >> more;
    }

    total = total * days;

    if (foodType == 1)
    {
        int serviceCharges = 50 * days;
        cout << "Room service charge: Rs." << serviceCharges << endl;
        total += serviceCharges;
    }

    return total;
}

// ---------------- BILL (FRIEND FUNCTION) ----------------
float generateBill(Customer c, int foodcost)
{
    int roomTotal = c.price * c.days;
    int wifiTotal = c.wifi * c.days;
    int subtotal = roomTotal + wifiTotal + foodcost;
    float gst = subtotal * GST;
    float total = subtotal + gst;

    cout << "\n------------ COMFORT HEAVEN BILL ------------\n";
    cout << "Name       : " << c.name << endl;
    cout << "Phone      : " << c.phone << endl;
    cout << "Room       : " << c.roomNo << " (" << c.type << " " << c.ac << ")\n";
    cout << "Days       : " << c.days << endl;
    cout << "Check-In   : " << c.checkin << endl;
    cout << "Check-Out  : " << c.checkout << endl;

    cout << "\n--------------------CHARGES------------------\n";
    cout << "Room Charges : Rs." << roomTotal << endl;
    cout << "WiFi Charges : Rs." << wifiTotal << endl;
    cout << "Food Charges : Rs." << foodcost << endl;
    cout << "GST (18%)    : Rs." << gst << endl;

    cout << "Total (Including GST) : Rs." << total << endl;
    cout << "----------------------------------------------\n";
    cout << "----------HOPE YOU ENJOYED YOUR STAY----------\n";
    cout << "*-*-*-*-*-*-THANK YOU, VISIT AGAIN!-*-*-*-*-*-*\n";
    cout << "----------------------------------------------\n";

    return total;
}

//---------------- BOOKING ----------------
void booking()
{
    Customer c;
    showRooms();

    cout << "\n-------BOOK ROOM OF YOUR CHOICE-------\n";

    // Customer ID
    do
    {
        cout << "\nEnter customer ID    : ";
        cin >> c.id;
        if (IsExists(c.id))
            cout << "OOPS!!! ID already exists! Please try again!\n";
    } while (IsExists(c.id));

    // Name
    cout << "Enter Name           : ";
    cin.ignore();
    getline(cin, c.name);

    // -------- 10-DIGIT PHONE VALIDATION --------
    do
    {
        cout << "Enter Phone (10 digits): ";
        cin >> c.phone;
        if (!isValidPhone(c.phone))
            cout << "Invalid phone! Enter exactly 10 digits.\n";
    } while (!isValidPhone(c.phone));

    // Room selection
    cout << "Select Room No       : ";
    cin >> c.roomNo;

    // Read selected room details
    ifstream file("rooms.txt");
    string line;
    bool roomFound = false;

    while (getline(file, line))
    {
        stringstream ss(line);
        string room, type, ac, price, status;

        getline(ss, room, '|');
        getline(ss, type, '|');
        getline(ss, ac, '|');
        getline(ss, price, '|');
        getline(ss, status, '|');

        if (room == c.roomNo)
        {
            if (status == "1")
            {
                cout << "Room already booked! Please select another.\n";
                file.close();
                return;
            }
            c.type = type;
            c.ac = ac;
            stringstream(price) >> c.price;
            roomFound = true;
            break;
        }
    }
    file.close();

    if (!roomFound)
    {
        cout << "Room not found!\n";
        return;
    }

    // Email
    cout << "Enter Email ID       : ";
    cin.ignore();
    getline(cin, c.email);

    // People
    cout << "Enter number of people : ";
    cin >> c.people;

    // Days
    cout << "Enter number of days   : ";
    cin >> c.days;

    // Dates
    cout << "Enter Check-in date    : ";
    cin >> c.checkin;
    cout << "Enter Check-out date   : ";
    cin >> c.checkout;

    // Food
    c.foodCost = calculateFoodBill(c.food, c.days);

    // WiFi logic (free for AC rooms)
    if (c.ac == "AC")
        c.wifi = 0;
    else
        c.wifi = 100;

    updateRoom(c.roomNo, "1");

    c.totalBill = generateBill(c, c.foodCost);

    // -------- SAVE IN STRUCTURED FORMAT --------
    // Check if file is empty to write header
    ifstream checkFile("customers.txt");
    bool isEmpty = (checkFile.peek() == ifstream::traits_type::eof());
    checkFile.close();

    ofstream out("customers.txt", ios::app);

    if (isEmpty)
        out << "ID|Name|Phone|Email|Room|Type|AC|People|Days|CheckIn|CheckOut|Food|WiFi|FoodCost|TotalBill\n";
        out << "----------------------------------------------------------------------------------------------------\n";

    out << c.id << "|"
        << c.name << "|"
        << c.phone << "|"
        << c.email << "|"
        << c.roomNo << "|"
        << c.type << "|"
        << c.ac << "|"
        << c.people << "|"
        << c.days << "|"
        << c.checkin << "|"
        << c.checkout << "|"
        << c.food << "|"
        << c.wifi << "|"
        << c.foodCost << "|"
        << c.totalBill << "\n";

    out.close();

    cout << "\nBooking Successful!\n";
}

//searching for a customer by admin
void searchCustomer()
{
    string id;
    cout << "Enter Customer ID: ";
    cin >> id;

    ifstream file("customers.txt");
    string line;
    bool found = false;

    cout << "\n+---------------------------------------------------------------------------------------------------------------------------------------------------------------+\n";
    cout << left << setw(8)  << "ID"
         << setw(12) << "Name"
         << setw(12) << "Phone"
         << setw(22) << "Email"
         << setw(8)  << "Room"
         << setw(10) << "Type"
         << setw(6)  << "AC"
         << setw(8)  << "People"
         << setw(6)  << "Days"
         << setw(12) << "Check-In"
         << setw(12) << "Check-Out"
         << setw(6)  << "Food"
         << setw(6)  << "WiFi"
         << setw(10) << "FoodCost"
         << setw(10) << "TotalBill"
         << endl;
    cout << "+----------------------------------------------------------------------------------------------------------------------------------------------------------------+\n";

    while (getline(file, line))
    {
        // Skip header and separator lines
        if (line.find("ID|") == 0 || line.find("---") == 0) continue;

        stringstream ss(line);
        string cid, name, phone, email, room, type, ac, people, days;
        string checkin, checkout, food, wifi, foodCost, totalBill;

        getline(ss, cid, '|');
        getline(ss, name, '|');
        getline(ss, phone, '|');
        getline(ss, email, '|');
        getline(ss, room, '|');
        getline(ss, type, '|');
        getline(ss, ac, '|');
        getline(ss, people, '|');
        getline(ss, days, '|');
        getline(ss, checkin, '|');
        getline(ss, checkout, '|');
        getline(ss, food, '|');
        getline(ss, wifi, '|');
        getline(ss, foodCost, '|');
        getline(ss, totalBill, '|');

        if (cid == id)
        {
            cout << left << setw(8)  << cid
                 << setw(12) << name
                 << setw(12) << phone
                 << setw(22) << email
                 << setw(8)  << room
                 << setw(10) << type
                 << setw(6)  << ac
                 << setw(8)  << people
                 << setw(6)  << days
                 << setw(12) << checkin
                 << setw(12) << checkout
                 << setw(6)  << (food == "1" ? "RmSvc" : (food == "2" ? "Rest" : "None"))
                 << setw(6)  << wifi
                 << setw(10) << foodCost
                 << setw(10) << totalBill
                 << endl;
            cout << "+-------------------------------------------------------------------------------------------------------------------------------------------------------------+\n";
            found = true;
            break;
        }
    }

    if (!found)
        cout << "Customer not found!\n";

    file.close();
}

//Check out of customer and updating the data
void checkout()
{
    string id;
    cout << "Enter customer ID: ";
    cin >> id;

    ifstream file("customers.txt");
    ofstream temp("temp2.txt");
    string line;
    bool found = false;

    while (getline(file, line))
    {
        // Always keep header and separator lines
        if (line.find("ID|") == 0 || line.find("---") == 0)
        {
            temp << line << "\n";
            continue;
        }

        if (line.find(id) == string::npos)
        {
            temp << line << "\n";
        }
        else
        {
            // Extract room number (5th field) to free it
            stringstream ss(line);
            string rid;
            for (int i = 0; i < 5; i++)
                getline(ss, rid, '|');

            updateRoom(rid, "0");
            found = true;
        }
    }

    file.close();
    temp.close();
    remove("customers.txt");
    rename("temp2.txt", "customers.txt");

    if (found)
        cout << "Checked out successfully!\n";
    else
        cout << "Customer ID not found!\n";
}

//login
int login()
{
    string user, pass;
    cout << "Username : ";
    cin >> user;
    cout << "Password : ";
    cin >> pass;

    return (user == "admin" && pass == "1234");
}

void viewCustomers()
{
    ifstream file("customers.txt");
    string line;

    cout << "\n+-----------------------------------------------------------------------------------------------------------------------------------------------------+\n";
    cout << left << setw(8)  << "ID"
         << setw(12) << "Name"
         << setw(12) << "Phone"
         << setw(22) << "Email"
         << setw(8)  << "Room"
         << setw(10) << "Type"
         << setw(6)  << "AC"
         << setw(8)  << "People"
         << setw(6)  << "Days"
         << setw(12) << "Check-In"
         << setw(12) << "Check-Out"
         << setw(8)  << "Food"
         << setw(8)  << "WiFi"
         << setw(12) << "TotalBill"
         << endl;
    cout << "+-------------------------------------------------------------------------------------------------------------------------------------------------------+\n";

    while (getline(file, line))
    {
        // Skip header and separator lines
        if (line.find("ID|") == 0 || line.find("---") == 0) continue;

        stringstream ss(line);
        string id, name, phone, email, room, type, ac, people, days;
        string checkin, checkout, food, wifi, foodCost, totalBill;

        getline(ss, id, '|');
        getline(ss, name, '|');
        getline(ss, phone, '|');
        getline(ss, email, '|');
        getline(ss, room, '|');
        getline(ss, type, '|');
        getline(ss, ac, '|');
        getline(ss, people, '|');
        getline(ss, days, '|');
        getline(ss, checkin, '|');
        getline(ss, checkout, '|');
        getline(ss, food, '|');
        getline(ss, wifi, '|');
        getline(ss, foodCost, '|');
        getline(ss, totalBill, '|');

        cout << left << setw(8)  << id
             << setw(12) << name
             << setw(12) << phone
             << setw(22) << email
             << setw(8)  << room
             << setw(10) << type
             << setw(6)  << ac
             << setw(8)  << people
             << setw(6)  << days
             << setw(12) << checkin
             << setw(12) << checkout
             << setw(8)  << (food == "1" ? "RmSvc" : (food == "2" ? "Rest" : "None"))
             << setw(8)  << wifi
             << setw(12) << totalBill
             << endl;
        cout << "+------------------------------------------------------------------------------------------------------------------------------------------------------+\n";
    }

    file.close();
}

int main()
{
    int mode;

    cout << "+--------------COMFORT HEAVEN---------------+\n";
    cout << "\n+===========================================+\n";
    cout << "|    WELCOME TO HOTEL COMFORT HEAVEN        |\n";
    cout << "|         RELAX.RECHARGE.ENJOY              |\n";
    cout << "+===========================================+\n";
    cout << "1. Admin Login\n";
    cout << "2. Customer Booking\n";
    cout << "Enter choice : ";
    cin >> mode;

    if (mode == 1)
    {
        if (!login())
        {
            cout << "Invalid Login!\n";
            return 0;
        }

        int choice;
        do
        {
            cout << "\n+--- ADMIN MENU ---+\n";
            cout << "|1. View Customers |\n";
            cout << "|2. Search         |\n";
            cout << "|3. Checkout       |\n";
            cout << "|0. Exit           |\n";
            cout << "+------------------+\n";
            cout << "Enter your choice: ";
            cin >> choice;

            if (choice == 1)
                viewCustomers();
            else if (choice == 2)
                searchCustomer();
            else if (choice == 3)
                checkout();

        } while (choice != 0);
    }
    else if (mode == 2)
    {
        booking();
    }
    else
    {
        cout << "Invalid choice!\n";
    }

    return 0;
}
