**Summary:**

This CLI feature was created to distribute tokens to previously whitelisted investors.

**How it works**

Input the above command for your associated token you have already created
It then processes your already whitelisted investors list and distributes tokens to them

**How to Use this CLI Feature (Instructions):**

To Start, Run: 
```
$ node CLI/polymath-cli mi <token symbol> 
```

**Example:**
```
polymath-core charlesst.louis$ node CLI/polymath-cli mi LFV
```

## Output: 
```
Running the Multimint script

Processing investor CSV upload. Batch size is undefined accounts per transaction

      --------------------------------------------
      ----------- Parsing the csv file -----------
      --------------------------------------------
    
Token deployed at address 0xE447e88c37017550a9f85511cDaAEbC9529e845b.
****************************************************************************************

************* Minting of tokens is only allowed before the STO get attached ************

****************************************************************************************
```

**Troubleshooting / FAQs**

-Typical batch sizes will be 75. 
-Must be in CSV format
