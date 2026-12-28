## Requirements

- JDK 17 or newer.

## How to Run the Project

1. Open a terminal in the `WalletWise` project root folder.
2. Compile the Java files:

```bash
javac -d out src/Main.java src/model/*.java src/service/*.java src/storage/*.java src/ui/*.java
```

3. Run the program:

```bash
java -cp out Main
```

## Data Storage

The program reads and writes `walletwise_data.txt` in the project root.

The following information is saved immediately:
- Income
- Expenses
- Shared expenses
- Budget changes

The data file is rewritten with the complete current profile, budgets, and transaction history, so previous transactions are retained.

## Data Format

The application uses the following data formats:

- `PROFILE|serial-number|name`
- `BUDGET|serial-number|YYYY-MM|amount|1`
- `TX|serial-number|type|amount|category|description|YYYY-MM-DD|1`

The loader also supports the older data format from the original single-file version.

## Team Members

@KSarvagna
@SVHomika
@dsaivarsha25
