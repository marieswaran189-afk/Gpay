# Real-Time Parallel GPay Transaction Monitoring System with Custom Socket Slicing
# What this project actually does (plain English)

Imagine 3 GPay payment gateways (GPay-Chennai-01, GPay-Bangalore-01, GPay-Mumbai-01) continuously sending payment events like Payment Successful, Money Received, Money Sent, Bank Transfer, UPI Request, or Transaction Failed.

Our job is to build a daemon (background program) that:

Connects to all 3 GPay gateways simultaneously using multiple threads.
Receives payment transactions live as they occur.
Splits the continuous TCP byte stream into individual payment records (socket slicing).
Validates each payment record using Regular Expressions (Regex).
Dynamically partitions valid transactions into separate binary files based on Gateway + Transaction Type.
Stores each transaction in a compact binary format using struct.pack() instead of JSON or CSV.
Files
gpay_transaction_simulator.py

Simulates multiple GPay servers continuously generating UPI transactions.

gpay_transaction_harvester_daemon.py

Main daemon that

Connects to every payment gateway
Receives transactions
Performs socket slicing
Validates using Regex
Partitions data
Writes binary records
read_binary_transactions.py

Reads generated binary files and converts them back into readable payment records.

gpay_partitions/

Automatically created output folder.

Example files:

GPay-Chennai-01_PAYMENT.bin
GPay-Chennai-01_RECEIVED.bin
GPay-Chennai-01_TRANSFER.bin
GPay-Bangalore-01_FAILED.bin
GPay-Mumbai-01_REQUEST.bin
Example Transaction
2026-07-14 15:20:10|GPay-Chennai-01|PAYMENT|TxnID=TXN987654|User=Rahul|Amount=₹1250
2026-07-14 15:21:32|GPay-Bangalore-01|RECEIVED|TxnID=TXN123789|User=Priya|Amount=₹850
2026-07-14 15:23:12|GPay-Mumbai-01|FAILED|TxnID=TXN456321|Reason=Insufficient Balance
How to run it
Terminal 1
python3 gpay_transaction_simulator.py

Keep it running.

Terminal 2
python3 gpay_transaction_harvester_daemon.py

Watch live transaction statistics every 3 seconds.

After 10–15 seconds

Ctrl + C

to stop.

Verify binary files
python3 read_binary_transactions.py gpay_partitions/GPay-Chennai-01_PAYMENT.bin
Requirement Mapping
Requirement	Implementation
Multi-threaded monitoring daemon	One thread per GPay gateway
TCP Socket monitoring	socket.connect()
Real-time stream parsing	Buffer + Socket Slicing
Regex Validation	PAYMENT_PATTERN regex
Dynamic partitioning	Gateway + Transaction Type
Binary storage	struct.pack()
Why this design?
TCP sends continuous byte streams rather than complete messages, so socket slicing reconstructs individual payment records.
Binary encoding with struct.pack() provides faster read/write operations and reduced storage compared to JSON or CSV.
Partitioning transactions by Gateway and Transaction Type enables quick retrieval without scanning a single large file.
The architecture is scalable and suitable for high-volume digital payment systems.
