**Summary:**
This CLI feature allows the user to view modules attached to a token and their respective status.

**How it works**

This CLI feature allows you to options to add functionality to your STO by adding modules, pausing them, removing them and much more. The detailed options list below is what you will see when you run the Module manager CLI command: 

1. Add a module
2. Pause / unpause a module
3. Archive a module
4. Unarchive a module
5. Remove a module
6. Change module budget
7. Whitelist an address for a year
8. Mint tokens
9. Freeze minting permanently

**How to Use this CLI feature (Instructions):**

IMPORTANT: The questions you will be prompted to answer will be in BOLD during the example code snippets and step-by-step instructions. 

To Start the module manager, run the following command:
```
$ node CLI/polymath-cli module_manager  OR   $ node CLI/polymath-cli mm
```

## Example Output: 
```
******************************************
Welcome to the Command-Line Module Manager
******************************************

    *******************    User Information    ********************
    - Address:           0x23f95b881149018E3240A6c98d4Ec3A111aDc5DF
    - POLY balance:      1000099000
    - ETH balance:       91.37603735
   
Enter the symbol of the registered security token you issued:

Enter the symbol of the registered security token you issued: LFV

    *******************    User Information    ********************
    - Address:           0x23f95b881149018E3240A6c98d4Ec3A111aDc5DF
    - POLY balance:      1000099000
    - ETH balance:       91.37603735
    

    **************    Security Token Information    ***************
    - Address:           0xE447e88c37017550a9f85511cDaAEbC9529e845b
    - Token symbol:      LFV
    - Total supply:      501000 LFV
    - User balance:      501000 LFV
    

    ******************    Module Information    *******************
    - Permission Manager:   None
    - Transfer Manager:     1
    - STO:                  1
    - Checkpoint:           None
    

 Transfer Manager Modules:
    - GeneralTransferManager is Unarchived and Unpaused at 0xd297c6e265Dd77Af9aCeCa80f214F86221C1F648

    STO Modules:
    - USDTieredSTO is Unarchived and Unpaused at 0xf01BAef9aF128d3Dc3a939D841d68252aaB8f68B

[1] Add a module
[2] Pause / unpause a module
[3] Archive a module
[4] Unarchive a module
[5] Remove a module
[6] Change module budget
[7] Whitelist an address for a year
[8] Mint tokens
[9] Freeze minting permanently
[a] Exit
```
**Once the Module Manager is Launched, you can see your User Information that is related to your account / address**

## Troubleshooting / FAQs

Options [3],[7],[8] are the only working options at the moment. 