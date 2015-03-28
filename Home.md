Welcome to the BLT wiki!

## database promotion steps
* Identify columns that will be dropped
* Migrate any existing data as appropriate
* Restore LCCHPPublic to LCCHPTest
* Run Visual Studio Schema compare tool to compare LCCHPDev and LCCHPTest
* Update using Schema compare tool
* Work out any kinks and repeat until schema update works
* Run Visual Studio Schema compare tool to compare LCCHPDev and LCCHPPublc
* Update using Schema compare tool
