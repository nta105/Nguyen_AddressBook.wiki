Section A: Description

A.1) State of System
Our system is fully functional with all features working as designed. Comprehensive testing, including unit and integration tests, has been conducted to ensure functionality and robustness. Debugging processes, including the use of breakpoints, have not identified any unresolved issues. The system includes comprehensive error handling to maintain stability under various conditions, indicating readiness for deployment without known defects.

A.2) List of Classes

Main Classes:
* AddressBookApplication: Initializes and orchestrates the application flow, setting up the user interface.
* Menu: Handles user interface interactions, processing user inputs and commands.
* AddressBook: Manages address book entries, utilizing TreeMap<String, TreeSet<AddressEntry>> for efficient data organization and access.
* AddressEntry: Defines the structure for individual entries in the address book, including personal and contact details.

Test Classes:
* AddressBookTest: Tests the functionality of the AddressBook class, ensuring correct operation across its methods.
* AddressEntryTest: Focuses on testing the AddressEntry class, verifying the integrity and correctness of entry data.
* MenuTest: Verifies the Menu class's ability to handle user inputs and execute the corresponding actions accurately.
* This structure ensures a robust and maintainable system, with a clear division between application logic and testing concerns.


Section B: Javadoc

https://nta105.github.io/Nguyen_AddressBook/


Section C: UML/Design: 

UML diagram
![](https://github.com/nta105/Nguyen_AddressBook/blob/main/UML%20diagram.png)

Section D:
D.1) Work Instance 1: Read in entries from data file followed by listing. The data file must contain a minimum of 5 addresses. Show output screenshot and also show corresponding contents of data file

![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D1.png)

![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D1-2.png)

Here is the content of the entry.txt file
![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D1-3.png)


D.2) Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing

![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D2.png)

![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D2-2.png)


D.3) Work Intsance 3: immediately folllowing D.2 do a removal of a entry followed by a listing

![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D3.png)

![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D3-2.png)

D.4) Work Instance 4: immediately following D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.

![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20D4.png)

Section E:

Screenshot of code tree:
![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20of%20code%20tree.png)

Screenshot of commits:
![](https://github.com/nta105/Nguyen_AddressBook/blob/main/Screenshot%20of%20commits.png)

Section F : Demonstrate Project

https://youtu.be/BWZUOZayBhA
