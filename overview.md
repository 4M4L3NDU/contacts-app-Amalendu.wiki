# Overview

The system is a CLI Contacts application written in Python.

features:
- Add a contact
- Delete a contact
- Update contact details
- Search for a contact
- Sort contacts alphabetically

## Class Structure

### Contact
Stores individual contact details:
- Name
- Phone number
- Email address

### ContactsManager
Manages all contacts and provides methods for:
- Adding contacts
- Deleting contacts
- Updating contacts
- Searching contacts
- Sorting contacts using merge sort

Contacts are stored in a Python dictionary where the key is the contact name and the value is a Contact object.
