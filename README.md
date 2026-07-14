# Real-Time Parallel GPay Transaction Monitoring System with Custom Socket Slicing
## What this project actually does (plain English)

Imagine 3 Google Pay servers (GPay-Chennai-01, GPay-Bangalore-01, GPay-Mumbai-01) constantly sending UPI transaction updates such as Payment Successful, Money Sent, Money Received, Bank Transfer, UPI Request, or Transaction Failed.

Our job is to build a daemon (background program) that:

Connects to all 3 GPay servers at the same time (multi-threaded)
Listens to every UPI transaction live as it arrives
Splits the incoming byte stream into individual transaction records (this is the socket slicing part — TCP gives us a stream of bytes, not complete transaction messages)
Validates every transaction using a Regular Expression (regex validation)
Sorts valid transactions into separate binary files — one file for each GPay Server + Transaction Type combination (dynamic partitioning)
Stores each transaction in a compact binary format (raw binary buffers) instead of plain text, making storage smaller and faster
# Files
gpay_transaction_simulator.py — simulates 3 live Google Pay servers continuously sending UPI transaction logs
gpay_transaction_harvester_daemon.py — the actual assignment deliverable: the multi-threaded daemon that connects to GPay servers, slices incoming socket data, validates transactions, partitions them, and stores them in binary format
read_binary_transactions.py — reads the generated binary transaction files and converts them back into readable UPI transaction records (useful for demo/viva)
gpay_partitions/ — output folder automatically created, containing one .bin file for every GPay Server + Transaction Type combination
# How to run it (2 terminals)
    Terminal 1: 
    python3 gpay_transaction_simulator.py

Leave this running — it continuously generates Google Pay transaction logs.

      Terminal 2: 
       python3 gpay_transaction_harvester_daemon.py

Watch the live transaction statistics print every 3 seconds.

Let it run for 10–15 seconds, then press Ctrl+C to stop it cleanly (this closes all partition files properly).

To verify/inspect the output:
python3 read_binary_transactions.py gpay_partitions/GPay-Chennai-01_PAYMENT.bin

You can try this on any .bin file inside the gpay_partitions/ folder.

It will decode the binary records back into readable Google Pay transaction logs.

# How each requirement in the task description maps to the code
Requirement	Where it lives
"multi-threaded GPay transaction monitoring daemon"	gpay_transaction_harvester_daemon.py — one threading.Thread per GPay server inside the if __name__ == "__main__" block
"opens TCP sockets to monitor GPay servers"	harvest_from_gpay() — socket.connect((HOST, port))
"parse stream buffers in real-time"	buffer += chunk and while b"\n" in buffer loop inside harvest_from_gpay()
"execute regular expression validations"	LOG_PATTERN regex + process_line()
"partition transactions into dynamic structured payloads"	payload = {...} dictionary + get_partition_file(), which automatically creates new binary files for every GPay Server + Transaction Type combination
"write to partitioned local raw binary buffers"	encode_record() (custom struct.pack() binary layout) + write_payload()
# Why this design (in case you're asked "why not just use JSON/CSV?")
* TCP is a stream protocol — it has no concept of complete transaction messages, only a continuous stream of bytes. Therefore, the program manually buffers incoming bytes and slices them into individual UPI transaction records.
* Binary encoding (struct.pack) uses less storage and is much faster to read and write than plain text formats such as JSON or CSV, making it more suitable for high-volume digital payment processing.
* Partitioning transactions by GPay Server + Transaction Type allows the system to quickly locate specific transactions without scanning one huge file. This follows the same partitioning concept used in Big Data technologies such as Hadoop and Apache Spark.
# Things worth mentioning if faculty asks follow-up questions
* Thread safety: every binary partition file has its own threading.Lock, ensuring that multiple GPay server threads cannot write to the same file simultaneously and corrupt data.
* Malformed transaction handling: the simulator intentionally sends corrupted transaction lines about 5% of the time. These fail regex validation, are automatically rejected, and are counted as REJECTED in the live statistics dashboard.
* Scalability: adding another Google Pay server only requires adding one more entry to the GPAY_SERVERS list. New partition files are created automatically without modifying the core logic.
* Real-world relevance: the same architecture can be extended for Google Pay transaction monitoring, UPI payment processing, PhonePe and Paytm gateway monitoring, fraud detection systems, digital wallet analytics, and centralized fintech transaction collection.
