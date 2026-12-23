# Banking Transaction System

A simple Java console application that demonstrates thread-safe bank account transfers using `ReentrantLock`.

## Features

- Three bank accounts with configurable initial balances
- Transfers between accounts with insufficient-funds checks
- Consistent account-lock ordering to reduce the risk of deadlocks
- Reentrant locks for safe read, deposit, and withdrawal operations
- Sequential transfer threads and a concurrent balance-reading thread
- Final account balance output

## Project Structure

```text
src/main/java/
├── Main.java             # Application entry point and thread setup
├── BankAccount.java      # Account balance and lock behavior
└── TransactionSystem.java # Account lookup and transfer logic
pom.xml                   # Maven project configuration
```

## Requirements

- Java 23 or newer
- Apache Maven

## Run the Application

From the project root:

```bash
mvn compile
mvn exec:java -Dexec.mainClass=Main
```

Alternatively, compile and run the classes directly:

```bash
javac -d out src/main/java/*.java
java -cp out Main
```

## Example Output

```text
Account 1 Balance: $1000.0
Account 3 Balance: $1500.0
Transferred $100.0 from Account 1 to Account 2
Transferred $200.0 from Account 2 to Account 3
Transferred $50.0 from Account 3 to Account 1
Final Balances:
Account 1: Balance $950.0
Account 2: Balance $1900.0
Account 3: Balance $1650.0
```

The exact timing of the balance-reading thread and the order of final balances may vary.

## How It Works

`BankAccount` stores an account ID and balance. Its `ReentrantLock` serializes balance reads and writes.

`TransactionSystem.transfer()`:

1. Finds the source and destination accounts.
2. Locks both accounts in ascending account-ID order.
3. Checks that the source account has enough funds.
4. Withdraws from the source and deposits into the destination.
5. Unlocks both accounts in reverse order.
