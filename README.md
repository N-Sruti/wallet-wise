# WalletWise

## Run
Requires JDK 17 or newer.

Open a terminal in the `WalletWise` project root and run:

```powershell
javac -d out src/Main.java src/model/*.java src/service/*.java src/storage/*.java src/ui/*.java
java -cp out Main
```

The program reads and writes `walletwise_data.txt` in the project root. Income, expenses, shared expenses, and budget changes are saved immediately. The data file is rewritten with the complete current profile, budgets, and transaction history, so earlier transactions are retained.

## Data format
- `PROFILE|serial-number|name`
- `BUDGET|serial-number|YYYY-MM|amount|1`
- `TX|serial-number|type|amount|category|description|YYYY-MM-DD|1`

The loader also accepts the older format from the original single-file version.
