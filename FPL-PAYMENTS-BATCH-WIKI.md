### Description: 
Nightly payment batch file sent by vendor, IPAAS will pick it up, process it, identify the billing engine by customer number and call respective API to post payment to the billing engine.

### Flow's:
1) Gulf-payments-batch-flow.
2) FPL-payments-batch-flow.


### 1) Gulf-payments-batch-flow:-- 
             The Gulf payments batch flow will get the csv file from source folder and convert into json  format .
will process as a batch and send to moc service and get response form it and validate amount felled, once process is done will send to the consolidated report(success and failure count) over the mail. 

### 2) FPL-payments-batch-flow:-- 
The FPL payments batch flow will get the csv file from source folder and convert into json  format .
will process as a batch and send to moc service and get response form it and validate amount felled, once process is done will send to the consolidated report(success and failure count) over the mail.