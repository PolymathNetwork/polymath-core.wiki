## 2. Launching the CLI on Ganache

Before running Polymath CLI make sure data files in ./polymath-core/CLI/data are updated to include Ethereum addresses you control as well as lockup dates aligned with your testing goals.

**These files are:**
whitelist_data.csv: Whitelist data for the GeneralTransferManager Module.
<address>,<sellLockup>,<buyLockup>,<kycExpiryDate>
multi_mint_data.csv: Initial mint data for existing shareholders/pre-sale
<address>,<tokenAmount>
accredit_data.csv: Accreditation data for USD Tiered STO
<address>,<isAccredited>
**Example entries:**
	0x3270d07c6552d6334e485c4e8af41ce9e0c34cfd, true   -> Address 0x327… is accredited and will be able to bypass the per-investor investment limit.
0x92fdab26ac0c7ae2a40d45b09c9f74846697c40a, false  -> Address 0x92f… is NOT accredited and will NOT be able to bypass the per-investor investment limit.
nonAccreditedLimits_data.csv: Non accredited limits data for USD Tiered STO
<address>,<usdLimit>

## To run the CLI, type the following in your terminal command line:
```
$node CLI/polymath-cli <Feature Command>

```