Section A: Description of the Java Address Book System

A.1) State of System

The Java Address Book system is fully operational, performing all intended functionalities without any issues. A comprehensive suite of tests, including unit and integration tests, has been conducted to ensure the system's functionality and robustness. Detailed debugging processes, utilizing breakpoints and methodical code inspection, have been implemented to efficiently identify and resolve potential issues. The system is equipped with extensive error handling capabilities to ensure stability under various operational conditions, demonstrating its readiness for deployment.

A.2) List of Classes and Their Functionalities
* AddressBookApplication: Acts as the entry point for the application. It initializes the AddressBook, sets up a Scanner for input handling, and invokes the Menu to manage user interactions. This setup ensures all components are ready for the application's operation.

* Menu: Manages the user interface, enabling interactions between the user and the application. It offers options to load entries from a file, add a new entry, remove an existing entry, find entries, list all entries, and quit the application. Actions are executed based on user inputs, processed through a Scanner.

* AddressBook: At the core of the application, this class manages a collection of AddressEntry objects. It employs a TreeMap<String, TreeSet<AddressEntry>> for storing entries alphabetically by the last name, facilitating efficient retrieval and manipulation. The TreeMap structure ensures operations such as adding, removing, and searching are performed with logarithmic time complexity relative to the number of entries, enhancing efficiency as the address book expands.

* AddressEntry: Represents an individual entry in the Address Book, containing personal and contact information like name, address, phone number, and email. This class is streamlined for easy data management, with straightforward methods to set and retrieve information.

* MenuTest: Executes unit testing for the Menu class, simulating user input to assess the functionality of menu options. This includes testing the addition and removal of entries, listing entries, and quitting the application. Mockito is utilized to mock the AddressBook dependency, facilitating isolated testing of the Menu class.

* AddressBookTest: Undertakes unit tests on the AddressBook class, confirming its capability to accurately add and remove entries, list entries, and find entries based on a given prefix. It rigorously tests the system's core functionalities to ensure they operate as expected.

* AddressEntryTest: Targets the AddressEntry class for testing, ensuring the constructor appropriately initializes an entry with specified details and that all setters and getters operate correctly.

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
