Welcome to the Lim_AddressBook wiki!

Section A: Description
A.1)State of System: Everything works, provided the file provided does NOT have any missing information.
A.2)List of Classes: 
AddressBook: 
list() - O(n)
add() - O(1)
remove() - O(1)
findEntry(String findName) - O(n)
readFile(String fileName) - O(n)

AddressBookApplication:
loadFile() - O(1)
addEntry() - O(1)
removeEntry - O(1)
findEntry - O(n)

AddressEntry
getFirstName() - O(1)
setFirstName() - O(1)
getLastName() - O(1)
setLastName() - O(1)
getStreet() - O(1)
setStreet() - O(1)
getCity() - O(1)
setCity() - O(1)
getState() - O(1)
setState() - O(1)
getZip() - O(1)
setZip() - O(1)
getPhone() - O(1)
setPhone() - O(1)
setEmail() - O(1)
getEmail() - O(1)
compareTo() - O(1)

Menu
displayMenu() - O(1)
filePrompt() - O(1)
removeEntryPrompt() - O(1)
entryFoundPrompt() - O(1)
removeConfirmationPrompt() - O(1)
removeConfirmationOrSeeNextPrompt() - O(1)
findEntryPrompt() - O(1)
prompt_LastName() - O(1)
prompt_FirstName() - O(1)
prompt_Street() - O(1)
prompt_State() - O(1)
prompt_City() - O(1)
prompt_Zipcode() - O(1)
prompt_Email() - O(1)
invalidEntryPrompt() - O(1)
Section B: JavaDoc URL
Section C: UML/Design: contains the following
C.1) UML Class Hierarchy Diagram: showing Hierarchy and Cardinality and Object Associations for this project.

Section D: Working Screenshots: screenshots showing your Java Application working (capture screen dumps into a word document) for the following cases:
D.1) Work Instance 1: Read in entries from data file followed by listing. The data file must contain a minimum of 5 addresses. Show output screenshot and also show corresponding contents of data file

D.2) Work Instance 2: immediately following D.1 do an addition of new AddressEntry object followed by a listing
Show result of a new listing to standard output

D.3) Work Intsance 3: immediately folllowing D.2 do a removal of a entry followed by a listing

D.4) Work Instance 4: immediately following D.3 do a find using input that should retrieve at least one entry. Now do a find using input that should retrieve no entries.
Place screenshots of each find here.

Section E: commit history screenshots showing github repo commits + code tree
Section F: https://youtu.be/uay-FWRQAqQ