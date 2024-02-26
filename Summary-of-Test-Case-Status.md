# Summary of testcase status
This wiki records the test case status of the BRS test suite. It is also used to track unfinished tasks. Anyone interested, please fill in your name/organization in the owner column.
## SCT test
category | Riscv QEMU virt platform 
-- | -- |
[PASSED] | 228|
[PASSED WITH WARNINGS] | 2|
[NOT SUPPORTED] | 38|
[FAILED] | 8|
[SKIP] | 56(41 category)|
total | 332|

## FWTS test
Generate based on fwts report。
|Test|Pass|Fail|Abort|Warn|Skip|Info|Status|owner|
|----|----|----|-----|----|----|----|------|-----|
|acpitables|9|    |     |    |    |    |SMBIOS table missing Qemu support was under review and kernel support WIP||
|dmicheck|    |1|     |    |    |    |      |     |
|fadt|5|    |     |    |    |    |github issue #[37](https://github.com/intel/rv-brs-test-suite/issues/37)closed|     |
|madt|35|    |     |    |    |    |      |     |
|method|75|    |     |    |    |    |      |     |
|pptt|    |    |     |    |1|    |      |Patch under reviewing|
|rsdp|    |1|     |    |    |    |github issue #[68](https://github.com/intel/rv-brs-test-suite/issues/68)|     |
|spcr|    |    |     |    |3|    |      |Patch under reviewing|
|xsdt|1|    |     |    |    |    |      |     |
|Total|125|2|0|0|4|0|      |     |
# Detail test status
## sct:
|Category|Count|category|github issues|github issue status|Cause|Action plan|comments|owner|
| -------- | -- | -------- | ---------- | -------- | ---------- | -------- | ----------------- | -------- |
|Simple Network Protocol|16|skip|[#58](https://github.com/intel/rv-brs-test-suite/issues/58)|open|Default NIC E1000 without UNDI driver support.|Need to add UNDI driver --Need a doc such as ""an recommend of configuration/develop plan.|Ignore these failed test case results in the test report.|intel|
|Pxe Base Code|6|skip|[#58](https://github.com/intel/rv-brs-test-suite/issues/58)|open|same with above.|Need to add UNDI driver|Ignore these failed test case results in the test report.|intel|
|Rng Protocol|4|skip|[#59](https://github.com/intel/rv-brs-test-suite/issues/59)|open|RNG driver missing in FW.|FW Need implement a RNG driver||
|Hash2 Services Binding|8|skip|[#67](https://github.com/intel/rv-brs-test-suite/issues/67)|open|hash2 Protocol missing.|Need to support Add hash2 protocol in  FW.||intel|
|Firmware Management Protocol|2|skip|[#60](https://github.com/intel/rv-brs-test-suite/issues/60)|open|FW upgrade Funcation not implment.|Implements FW upgrade function||
|DriverModelTest |1|not support|[#61](https://github.com/intel/rv-brs-test-suite/issues/61)|open|"EFI_COMPONENT_NAME2_PROTOCOL test makes sense to ""Not Supported""  when some device drivers which doesn't meet controller driver test. "||Ignore these failed test case results in the test report. post-process script change needed.||
|ConsoleSupportTest|1|not support|[#62](https://github.com/intel/rv-brs-test-suite/issues/62)|open|Protocol missing|to be further debug|further debug needed||
| PCIBusSupportTest|16|not support|[#63](https://github.com/intel/rv-brs-test-suite/issues/63)|open|Test case missing  need argument for specific pci device(16)|"Add one example for test case which need argument , and update document about this."|Add example for PCI test case failure due to missing argument for a specific PCI device.||
| PCIBusSupportTest|15|skip|[#63](https://github.com/intel/rv-brs-test-suite/issues/63)|open|"Test case false alarm,Some tests are not suitable for PCI host controllers."|"Ignore* Some PCI functions are not suitable for all PCI devices, for example, RC PCI switch. These may fail due to false alarms."|Ignore these failed test case results in the test report.||
|BootServicesTest|2|fail|[#30](https://github.com/intel/rv-brs-test-suite/issues/30)[#31](https://github.com/intel/rv-brs-test-suite/issues/31)|open|MediaIo/Watchdog/smbios test fail.Fw develop work needed.|Fw develop work needed.||
