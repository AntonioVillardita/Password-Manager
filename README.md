
![](preview%201.png)
![](preview%202.png)
![](preview%203.png)
![](preview%204.png)

# Password Manager

## Description

A password manager developed in Python using the modern CustomTkinter graphical interface framework.

Before digital password managers became common, people often stored their credentials on paper, keeping usernames, email addresses, and passwords together in notebooks or handwritten lists. However, this approach comes with several risks: losing the information, damaging the paper, or allowing someone else to access it.

This project provides a digital alternative, allowing you to securely store and organize all your credentials in one place, without relying on paper records.

Developed almost entirely with AI assistance, but always under my direct supervision and with full involvement in the code.

## Functionality / Usage Example

1. Initial Setup – Master Password

When launched for the first time, the application displays a login screen where you can create your encrypted Vault by setting a Master Password.

The Master Password is the key to accessing all your stored credentials. You must authenticate with it before gaining access to your Vault and its contents.

Important: Your Master Password is essential. Make sure you never forget it.

2. Main Dashboard

Once the Vault has been created and successfully unlocked, you are taken to the main dashboard.

The interface displays all your saved credentials in individual rows, showing only the platform name and username for each entry.

Below the list, three input fields allow you to enter the information required to save or update credentials.

3. Adding and Updating Credentials

Platform / Website: Enter the name of the website or platform associated with the credentials.

Username: You can enter a username, an email address, or both.

Password: Enter the password associated with the account.

The "ADD / UPDATE" button serves two purposes:

Add: Saves a new set of credentials.

Update: Modifies an existing entry.

To update an existing platform, simply enter the new information in the three input fields.

Make sure the platform name matches the existing entry correctly so that the application can identify which credentials need to be updated.

4. Retrieving Passwords

Whenever you need to retrieve a saved password, simply enter the platform name in the "WEBSITE" field and click "COPY PASSWORD".

The password is automatically copied to your system clipboard, ready to be pasted wherever needed.

For security reasons, clipboard access is temporary: the copied password is automatically cleared after 15 seconds.

5. Deleting Credentials

To permanently delete a platform's saved credentials, enter its name in the "WEBSITE" field and click "DELETE".

The corresponding entry is then removed from the Vault.

6. Logout

The "LOGOUT" button takes you back to the login screen, allowing you to lock your Vault and return to the authentication stage.

## Technical Structure

After the Vault is created, the application generates a vault.json file, which acts as the local database used to store and retrieve credentials whenever necessary.

For security purposes, I implemented the following measures:

Master Password Authentication: Access to the Vault is protected by a Master Password.

Password Masking: Characters entered in the password field are hidden and displayed as asterisks (*).

Temporary Clipboard Access: Retrieved passwords are copied to the clipboard and automatically cleared after 15 seconds.

Fernet Encryption: The vault.json file and all the data stored inside it are protected using Fernet symmetric encryption, provided by the Python cryptography library.

## Installation

**Python v3.7 or later is required.**  
[Update](https://www.python.org/downloads/)

**Update PIP:**
```
python -m pip install --upgrade pip
```

**Install the CustomTkinter GUI framework:**  
```
pip install customtkinter
```

**Install the cryptography library**
```
pip install cryptography
```
