Question 1: Encapsulation – Mobile Money Wallet

Introduction

This question demonstrates the concept of encapsulation in Java by developing a simple Mobile Money Wallet system called MoMoWallet.

Encapsulation is one of the four main principles of Object-Oriented Programming. It involves protecting data by making fields private and providing public methods to access or modify the data safely.

Classes Created

1. MoMoWallet.java – Contains the wallet information and methods for depositing, withdrawing, transferring money and changing PINs.
2. WalletTest.java – Tests the wallet operations and checks both valid and invalid transactions.

Features Implemented

* Private fields to protect sensitive wallet information.
* Constructor validation for phone numbers and PINs.
* Deposit functionality.
* Withdrawal functionality with PIN verification.
* Money transfer between wallets.
* Daily withdrawal limit of GHS 5,000.
* PIN changing functionality.
* Transaction counting.
* Masked phone number display.
* Overridden toString() method to display wallet information.

How to Compile and Run

Open the terminal and navigate to the question folder:

cd q1-encapsulation

Compile the Java files:

javac *.java

Run the test program:

java WalletTest

Program Output

[Paste the actual output from WalletTest.java here after running the program.]

Explanation

1. Why does the class have no setBalance()?

The class does not have a setBalance() method because the balance should not be changed directly from outside the class.

All changes to the balance must happen through authorised methods such as deposit(), withdraw() and transfer(). These methods check the transaction rules before changing the balance.

2. Why does the class have no getPin()?

The class does not have a getPin() method because the PIN is private and confidential. Allowing other classes to access the PIN could expose the wallet owner’s security information.

3. What could go wrong if balance were public?

If the balance were public, other programs or users could change it directly without following the wallet’s transaction rules.

This could lead to unauthorised transactions, incorrect balances, fraud and loss of money.

Conclusion

This question demonstrates encapsulation by protecting the wallet’s sensitive information using private fields and allowing controlled access through public methods.
