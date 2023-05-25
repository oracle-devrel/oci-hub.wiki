# Assess your OCI security posture against best practices aligned to CIS benchmarks.

[![OCI Health Checks](https://github.com/oracle-devrel/oci-hub/assets/507743/08f95e29-578a-4463-b31a-a9695faa3186)](https://youtu.be/EzjKLxfxaAM)

## Objective
The aim of this OCI Security Check self-service is to improve the security posture of your Oracle Cloud Workloads and address the essential cyber hygiene in OCI. This health check can be included as part of a cybersecurity program to periodically run this assessment and enhance the security of your OCI environment

## Overview

OCI Security Health Check focuses on business-critical workloads running in Oracle Cloud requiring a strong security posture will be assessed against [CIS Benchmarks for OCI](https://www.cisecurity.org/benchmark/oracle_cloud). The results of this assessment, including recommendations of OCI Security best security practices are auto generated in a HTML file.

OCI Security Health Check focuses on technical configuration settings and security controls, in the OCI tenancy against [CIS Foundations Benchmarks for OCI](https://www.cisecurity.org/benchmark/Oracle_Cloud)

The benchmarks are non-intrusive, assessing the OCI configuration, and will not affect the
 performance of your OCI environment. This exercise will also help you run assessments independently and periodically, create a program and help maintain your security posture. 

**Note**: To comply with CIS Terms and Conditions, distribution of the CIS Foundations Benchmark documents to our customers is not allowed. Customers are required to [download](https://www.cisecurity.org/benchmark/Oracle_Cloud) the documents themselves.

![Picture 1](https://github.com/oracle-devrel/oci-hub/assets/507743/f8f1e89f-2953-4ea1-bcf3-c0adee0c79a3)

## Security Assessment Report
Health Check report is auto-generated post running the scripts and available to review in HTML format:

![Picture 2](https://github.com/oracle-devrel/oci-hub/assets/507743/d9886c36-dbf5-402a-8279-da3806a9cb2c)

## Next Steps
As an Oracle OCI customer, you can run the assessment scripts on your own and review the feedback report that is auto generated with recommendations on closing potential gaps
Requirements and Tools for this assessment
1.	Customer has Administrator access to OCI tenancy
2.	[OCI Cloud Shell](https://docs.oracle.com/en-us/iaas/Content/API/Concepts/devcloudshellintro.htm)

## Instructions
1.	Download the script distribution: [Standard Assessment](https://oradocs-prodapp.cec.ocp.oraclecloud.com/documents/fileview/D83DE5878C9EE2D45FD5600F3FD2762459BE371D98F1/_oci_assessment_standard_230320.zip) (Version 230320)
2.	Upload the distribution file to Cloud Shell
3.	Execute the following:
```bash
$ unzip -q oci-assessment<hit the tab key for name completion>
$ cd oci-assessment<hit the tab key for name completion>
$ ./standard.sh
```

## Resources
1.	[Health Check Overview Slides](https://github.com/oracle-devrel/oci-hub/files/11562675/OCI.Security.Health.Check.Overview.-.Standard.v1.2.pdf)
2.	[Overview Presentation Video](https://otube.oracle.com/media/OCI+Security+Health+Checks+Presentation/1_lj1jsqvu/221043923) -> move to OLL playlist?
3.	[Health Check Execution Walkthrough](https://otube.oracle.com/media/OCI+Security+Health+Check+Scripts+Walkthrough/1_owm9o9ue/221043923) -> OLL?
4.	[Health Check Playbook - Step by Step guide](https://oradocs.oracle.com/documents/fileview/D9F0F77FAE50425C04167A4CFC4543DBEE1FBC537219/_OCI_Security_HC_Standard-Playbook_v3.pdf)




