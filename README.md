# **Bluetooth SDP Memory-Corruption Vulnerability on ONCORD+ Infotainment**

By Revanth Kolla

Product: ONCORD+ Automotive Infotainment System

Report Date: 2026-12-28

CVE-xxxx-xxxxxx

CVSS:3.0/AV:A/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H **7.3 (High)**

# 

# **Contents:**

[**Bluetooth SDP Memory-Corruption Vulnerability on ONCORD+ Infotainment 1**](#bluetooth-sdp-memory-corruption-vulnerability-on-oncord-infotainment)

[**Contents: 2**](#contents)

[**1 Overview 3**](#overview)

> [1.1 Vulnerability Summary 3](#vulnerability-summary)
>
> [1.2 Affected device and Build 3](#affected-device-and-build)

[**2. Technical Findings 5**](#technical-findings)

> [2.1 Vulnerability Description 5](#vulnerability-description)
>
> [2.2 Target-Side Crash Evidence 5](#target-side-crash-evidence)

[**4. Impact and Assessment 8**](#impact-and-assessment)

> [4.1 Demonstrated Impact 8](#demonstrated-impact)
>
> [4.2 Vulnerability Classification 8](#vulnerability-classification)
>
> [4.3 CVSS Assessment 8](#cvss-assessment)

[**5. Background and CVE Attribution 9**](#background-and-cve-attribution)

[**6. Remediation Recommendations 10**](#remediation-recommendations)

[**7. Conclusion 11**](#conclusion)

# 

# **1 Overview**

## **1.1 Vulnerability Summary**

A Bluetooth SDP memory-corruption vulnerability was successfully reproduced on a physical ONCORD+ Automotive Infotainment System.

The issue occurs during Bluetooth Service Discovery Protocol (SDP) response processing. Testing caused the target's Android Bluetooth process, com.android.bluetooth, to terminate with a native segmentation fault.

The target-side tombstone identifies sdp_copy_raw_data() as the immediate crash location, called through process_service_search_attr_rsp().

The crash included an invalid memory address containing the controlled 0x41 pattern, establishing a memory-access failure in the target's native Bluetooth implementation.

The vulnerability is classified as a use-after-free (CWE-416) affecting SDP discovery data handling.

## **1.2 Affected device and Build**

The following information was collected directly from the target through UART:

|  |  |
|:---|----|
| **Parameter** | **Details** |
| Product Name | ONCORD+ Automotive IVI |
| Model | uis8581a2h10_Automotive |
| Android | 10 |
| Build ID | K4811_NWD_S212851.20250523.172148 |
| Android Application | NESCAFÉ É |
| Build fingerprint | SPRD/uis8581a2h10_Automotive/uis8581a2h10:10/QP1A.190711.020/20517:user/test-keys |
| Security Patch | 2021-07-05 |
| Platform | sp9863a |
| Kernel | 4.14.133 |
| Architecture | ARM64 |

### **Figure 1 - Target firmware and build Information\**
<img src="media/media/image1.png" style="width:7.5in;height:3.56944in" />

# **2. Technical Findings**

## **2.1 Vulnerability Description**

The vulnerability affects the Bluetooth SDP response-processing mechanism used during HFP service discovery.

During testing, the ONCORD+ device initiated SDP Service Search Attribute Requests for the Hands-Free Audio Gateway service (0x111F) over L2CAP PSM 0x0001.

The test exercised the HFP connection and SDP discovery lifecycle. The resulting interaction triggered an invalid memory access during SDP response processing.

The native execution path identified in the tombstone is:

memcpy()

└── sdp_copy_raw_data()

└── process_service_search_attr_rsp()

└── sdp_data_ind()

└── l2c_csm_execute()

└── l2c_rcv_acl_data()

The failure occurs inside memcpy(), called by sdp_copy_raw_data().

The observed behavior is consistent with a use-after-free involving SDP discovery data.

## **2.2 Target-Side Crash Evidence**

The Android tombstone recorded:

pid: 6271, tid: 6356

name: bt_main_thread

\>\>\> com.android.bluetooth \<\<\<

signal 11 (SIGSEGV)

code 1 (SEGV_MAPERR)

fault addr: 0x4141414141414141



The crash occurred in the target's native Bluetooth library:

/system/lib64/libbluetooth.so



Library Build ID:

debcd77af95f93b7fc36c300750fc3c1

### **Figure 2 – UART crash evidence**

### <img src="media/media/image2.png" style="width:7.5in;height:0.875in" />

### **Figure 3 – Native tombstone backtrace**

<img src="media/media/image3.png" style="width:7.5in;height:1.27778in" />

The fault address contains the repeated 0x41 pattern corresponding to the controlled A data used during testing.

This provides direct evidence of an invalid memory access in the target's SDP response-processing path.\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
\
**3. Steps to Reproduce**

**3.1 Test Environment**

|                     |                        |
|---------------------|------------------------|
| **Component**       | **Configuration**      |
| Workstation         | Kali Linux             |
| Bluetooth Adapter   | Intel AX201            |
| Bluetooth Interface | hci0                   |
| Framework           | Bumble 0.0.220         |
| Target              | ONCORD+ Automotive IVI |
| Target OS           | Android 10             |

**3.2 Reproduction Procedure**

The vulnerability was reproduced through a controlled Bluetooth Classic interaction.

1.  The testing workstation established the Bluetooth testing environment with the ONCORD+ unit.

2.  The target initiated HFP-related SDP discovery for UUID 0x111F.

3.  Repeated SDP discovery activity was observed during the connection lifecycle.

4.  The researcher-developed proof of concept exercised the relevant connection and SDP response-processing sequence.

5.  The target experienced a Bluetooth connection interruption.

6.  UART diagnostic collection confirmed a native crash in com.android.bluetooth.

The complete proof-of-concept implementation, execution logs and HCI capture are retained.

### 

# **4. Impact and Assessment**

## **4.1 Demonstrated Impact**

The following impact was confirmed on the physical ONCORD+ unit:

- Native crash of the Android Bluetooth system process.

- Bluetooth subsystem denial of service.

- Interruption of Bluetooth connectivity and associated profile functionality.

- Reproduction through Bluetooth communication from a separate testing workstation within radio range.

No arbitrary code execution, privilege escalation or vehicle-network manipulation was demonstrated.

## **4.2 Vulnerability Classification**

|                     |                                    |
|---------------------|------------------------------------|
| **Classification**  | **Value**                          |
| Vulnerability       | Use-After-Free / Memory Corruption |
| CWE                 | CWE-416                            |
| Affected component  | Android Bluetooth SDP              |
| Crash function      | sdp_copy_raw_data()                |
| Demonstrated impact | Denial of service                  |

## **4.3 CVSS Assessment**

This assumes Bluetooth proximity and prior device pairing is required. Only memory corruption has been established and not a full RCE (Remote Code Execution).

CVSS:3.0/AV:A/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H **7.3 (High)**

# **5. Background and CVE Attribution**

CVE-2025-48593 is a publicly documented Android Bluetooth use-after-free vulnerability involving HFP client initialization and SDP discovery database lifecycle handling.

Its associated Android source change addresses the handling of outstanding SDP discovery operations before reinitializing the HFP client control block.

This is relevant technical background because the ONCORD+ finding also involves HFP/SDP processing and a crash in the SDP response-handling path.

The ONCORD+ vulnerability is reported independently based on the physical-device reproduction documented.

# **6. Remediation Recommendations**

ONCORD's Bluetooth engineering team should:

1.  Review SDP discovery database allocation, release and reuse operations.

2.  Ensure pending SDP callbacks cannot access released discovery data.

3.  Review HFP teardown and control-block reinitialization logic.

4.  Validate memory references and buffer ownership in sdp_copy_raw_data().

5.  Compare the implementation against relevant Android Bluetooth security fixes.

6.  Perform regression testing for interrupted and repeated SDP discovery operations.

# 

# 

# 

# 

# 

# 

# 

# 

# **7. Conclusion**

A Bluetooth SDP memory-corruption vulnerability was successfully reproduced on the physical ONCORD+ Automotive Infotainment System.

The target-side tombstone confirms a native segmentation fault in com.android.bluetooth, with the backtrace identifying sdp_copy_raw_data() and process_service_search_attr_rsp().

The controlled 0x41 pattern appears in the fault address, demonstrating an invalid memory access during SDP response processing.

The demonstrated impact is denial of service affecting the Bluetooth subsystem.

**Confidentiality Notice**: This report is intended for the affected vendor and authorised vulnerability coordination parties. Cryptographic keys, pairing credentials and other sensitive protocol material are retained separately in the restricted research evidence archive and are not reproduced in this report.
