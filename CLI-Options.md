--gensig <email> Generates a new signature and saves to a file, returning the file to the user and submitting to the online storage (POST /certificates) returning the result to the user. ALSO stores the email that is in use

--sign <recipient> <file> Sends a file to the contract REST service with the current signature (/contracts/1)

--getcontracts Returns all contracts to be countersigned (/contracts/2)

--countersign <contractid> Countersigns a document returning the URL (/contracts/3)

--getcompleted <contractid> Gets a completed contract (/contracts/5)