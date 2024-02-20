# Summary of BRS Specification Coverage
### This page is used to track the test suite's coverage of standards. For uncovered content, there will be corresponding test plans. GitHub issues are also utilized to track the implementation progress of these plans.

|Requirement ID|Requirements|Comments|Test ID|Test plan <img width=200/> |Relate testcase|Github issue|
|----|----|----|----|--------|----|----|
|HR_010|RVA20S64 Profile [4], as BRS governs the interactions between 64-bit OS supervisor-mode software and 64-bit firmware, when employed.|Develop test case in kvm-unit-test,Andrew Jones(rv maintainer) seek out volunteers for most of the actual unit test development work. |MF_HR_010|1.Verify RVA22S64 Mandatory Base in cpuinfo.<br>2.Verify RVA22S64 Mandatory Extensions,<br>3.Verify RVA22S64 Optional Extensions.<br>4.Report status.||#[40](https://github.com/intel/rv-brs-test-suite/issues/40)|
|SBI_010|The SBI implementation MUST conform to SBI v1.0.||||
|SBI_020|The SBI implementation MUST implement the Hart State Management (HSM) extension.||||
|SBI_030|The System Reset (SRST) extension MUST be implemented.||||
|SBI_040|The Timer (TIME) extension MUST be implemented, if the RISC-V stimecmp / vstimecmp Extension () [10] is not available.||||
|SBI_050|The S-Mode IPI (IPI) extension MUST be implemented, if the Incoming MSI Controller (IMSIC) [11] is not available.||||
|SBI_060|The RFENCE (RFNC) extension MUST be implemented, if the Incoming MSI Controller (IMSIC) [11] is not available.||||
|SBI_070|The Performance Monitoring (PMU) extension MUST be implemented, if the counter delegation-related ISA extensions (S*csrind [12], Smcdeleg [13], Ssccfg [ 13]) are not present.||||
|UEFI_010|Implement a 64-bit UEFI firmware.||||
|UEFI_020|Meet the 3rd Party UEFI Certificate Authority (CA) requirements on UEFI memory mitigations [8].||||
|UEFI_030|Meet BRS-I specific memory map requirements:<br>• The default memory space attribute must be EFI_MEMORY_WB.• Enable address translation.<br>• Only use EfiRuntimeServicesData memory type for describing any SMBIOSdata structures.||||
|UEFI_040|An implementation MAY comply with the UEFI Platform Initialization Specification [16].|optional requirement, and some of them covered by existing testcase,no need new test case.|||
|UEFI_060|Declare a EFI_CONFORMANCE_PROFILES_UEFI_SPEC_GUID conformance profile.|18 protocols not covered by SCT, 64 covered. EFI_CONFORMANCE_PROFILES_UEFI_SPEC_GUID conformance profile must be declared, as the<br>BRS requirements are a superset of UEFI [9] (Section 2.6). In Section 2.6 of the UEFI 2.10 specification, there are approximately 82 EFI protocols and services (must/should/may), SCT whole test covers 146 UEFI protocols, there are UEFI 2.6 defined 18 including RR/CR (17: must, 1: may) protocols not covered by SCT. This is just a quick look, is full detail data protocol, service coverage, logical coverage, inside coverage needed? All protocol list in tab sct_uefi2.10-2.6-reuire protocol|||
|UEFI_070|Declare EFI_CONFORMANCE_PROFILE_BRS_1_0_SPEC_GUID conformance profile ({ 0x05453310, 0x0545, 0x0545, { 0x05, 0x45, 0x33, 0x05, 0x45, 0x33, 0x05, 0x45 }})<br>Only a system fully compliant to the requirements in this section may declare the<br>EFI_CONFORMANCE_PROFILE_BRS_1_0_SPEC_GUID conformance profile.||||
|USEC_010|Systems implementing UEFI Secure Boot MUST implement the EFI_SECURITY_ARCH_PROTOCOL and EFI_SECURITY2_ARCH_PROTOCOL protocols [16].||||
|USEC_020|Systems implementing a TPM MUST implement the TCG EFI Protocol Specification [17].||||
|UIO_020|Systems implementing EFI_GRAPHICS_OUTPUT_PROTOCOL SHOULD configure the frame buffer to be directly accessible|covered|||QueryMode_Func
|URT_010|Systems without a Real-Time Clock (RTC) MUST meet the following requirements:<br>• GetTime must be implemented (e.g. in terms of CPU cycle counter).<br>• SetTime must return EFI_UNSUPPORTED, and be appropriately described in EFI_RT_PROPERTIES_TABLE.||||
|URT_010|Systems without a Real-Time Clock (RTC) MUST meet the following requirements:• GetTime must be implemented (e.g. in terms of CPU cycle counter).• SetTime must return EFI_UNSUPPORTED, and be appropriately described in EFI_RT_PROPERTIES_TABLE.|How to check if a system without RTC, if the RTC is not an standard uefi driver.<br>Server platform spec:HPER_070:A battery-backed RTC or analogous timekeeping mechanism MUST be<br>implemented.<br>Add test case run after exit BS:GetTime return no-support.|||
|URT_020|Systems with a Real-Time Clock on an OS-managed bus (e.g. I2C, subject to arbiration issues due to access to the bus by the OS) MUST meet the following requirements:<br>• GetTime and SetTime must return EFI_UNSUPPORTED, when called after theUEFI boot services have been exited.<br>• GetTime and SetTime must be appropriately described in EFI_RT_PROPERTIES_TABLE.|Add test case after exit BS,can be added in RT test or OS|||
|URT_040|Non-volatile UEFI variables MUST persist across calls to the Reset System() runtime service call|covered|||SetTime_Func
|URT_050|UEFI Runtime Services MUST be able to update the variables directly without the aid of an OS.|covered|||variable related testcase:SetTime_Func
|URT_060|The following requirements MUST be met for systems with UEFI Secure Boot:<br>• Must support a minimum of 128 KB of non-volatile storage for UEFI variables.<br>• The maximum supported variable size must be at least 64 KB.<br>• The 'db' signature database variable EFI_IMAGE_SECURITY_DATABASE must be created with EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS, to prevent rollback attacks.<br>• The 'dbx' signature database variable EFI_IMAGE_SECURITY_DATABASE1must be created with EFI_VARIABLE_TIME_BASED_AUTHENTICATED_WRITE_ACCESS, to prevent rollback.|Need several testcase to cover each sub-requirement.|||
|UFU_010|Systems with updatable firmware MUST implement either an in-band or an out of-band firmware update mechanism.|Had capsule update test case , while how to test out-of-band update?|||
|UFU_020|Systems with in-band firmware updates MUST do so either via UpdateCapsule() UEFI runtime service ([9] Section 8.5.3) or Delivery of Capsules via file on Mass Storage Device ([9] Section 8.5.5).|covered|||QueryCapsuleCapabilities_Conf<br>QueryCapsuleCapabilities_Func<br>UpdateCapsule_Conf
|UFU_050|Systems implementing in-band firmware updates via UpdateCapsule MAY return EFI_UNSUPPORTED, when called after the UEFI boot services have been exited.|(MAY) not a must.|||
|ACPI_010|Be 64-bits clean.• RSDT must not be implemented, with RsdtAddress in RSDP set to 0.• 32-bit address fields must be 0.|covered|||RSDT test must failed
|ACPI_020|Implement the HW-Reduced ACPI Mode (no FACS table).|add HARDWARE_REDUCED_ACPI check in FADT|||
|ACPI_070|An SPCR table, if present, MUST meet the following requirements:• Revision 4 or later of SPCR.<br>• For NS16550-compatible UARTs:<br>? Use Interface Type 0x12 (16550-compatible with parameters defined in Generic Address Structure).? There must be a matching AML device object.|case exist, add test requirements|||
|AML_030|The Possible Resource Settings (_PRS) and Set Resource Settings (_SRS) device method SHOULD NOT be implemented.|_PRS test pass,should fail according to spec.need update case|||
|AML_080|Systems implementing a TAD must be functional without additional system specific OS drivers.||||
|SMBIOS_070|A Group Associations (Type 14) structure SHOULD be implemented|update fwts test case|||
|SMBIOS_090|A System Power Supplies (Type 39) structure SHOULD be implemented.|update fwts test case|||
|SMBIOS_120|A TPM Device (Type 43) structure MUST be implemented, when a TPM is present.|update fwts test case|||
|SMBIOS_130|A Processor Additional Information (Type 44) structure MUST be implemented.|update fwts test case|||
|SMBIOS_140|A Firmware Inventory Information (Type 45) structure SHOULD be implemented.|update fwts test case|||
|SMBIOS_150|A String Property (Type 46) structure SHOULD be implemented.|update fwts test case|||
