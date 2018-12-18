## How to set up and use the POLY Faucet

**Summary:** This is the Poly faucet for local private networks.

**How the Faucet Works**:

This feature is for getting the Issuer Account funded so that you can go through the processes of setting up your STO, editing it, launching it and much more. 

**How to Use this CLI Feature (Instructions):**

In order to get your issuer account funded you need to run the following commands to get POLY.

To start, run either of the following commands (note- the inputs in brackets are optional): 


```
$ node CLI/polymath-cli faucet [beneficiary] [amount]  OR  $ node CLI/polymath-cli f [beneficiary] [amount]
```

Example Output: 
```
***************************
Welcome to the POLY Faucet.
***************************

Issuer Account: 0x23f95b881149018E3240A6c98d4Ec3A111aDc5DF

Hello user, your current balance is  '99500 POLY'     
```

**Note**: Above you can see that the account had already been funded with a large POLY balance

```
[1] 250 POLY for ticker registration
[2] 500 POLY for token launch + ticker reg
[3] 20K POLY for CappedSTO Module
[4] 20.5K POLY for Ticker + Token + CappedSTO
[5] 100.5K POLY for Ticker + Token + USDTieredSTO
[6] As many POLY as you want
[7] 10K USD Tokens
[0] CANCEL
```
As seen above, you simply select the option you want for funding by choosing one of the number options.

Example Scenario: 
```
What do you want to do? [1...7 / 0]: 6
Selected: As many POLY as you want

Enter beneficiary of transfer ('0x23f95b881149018E3240A6c98d4Ec3A111aDc5DF'): 
Enter the no. of POLY Tokens: 1000000000
```
**Above, we selected a custom amount of Poly that I wanted**

Example Output: 
```
---- Transaction executed: getTokens - Gas limit provided: 43381 ----

  Your transaction is being processed. Please wait...
  TxHash: 0x762119aeefd2e2038357e598476a95b0a34eca5b9e67b150b2a283de36398357

  Congratulations! The transaction was successfully completed.
  Gas used: 36151 - Gas spent: 0.00180755 Ether
  Review it on Etherscan.
  TxHash: 0x762119aeefd2e2038357e598476a95b0a34eca5b9e67b150b2a283de36398357

Congratulations! balance of 0x23f95b881149018E3240A6c98d4Ec3A111aDc5DF address is 1000099500 POLY
```

Above, the account was just funded more POLY and I can now go about registering a ticket, setting my STO up, etc...

**Troubleshooting / FAQs**

N/A