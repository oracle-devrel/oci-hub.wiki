*“Security is not a product, Security is a process.”*

-- Diehl, E. (2016). Law 10: Security Is Not a Product, Security Is a Process. In: [Ten Laws for Security. Springer, Cham.](https://doi.org/10.1007/978-3-319-42641-9_10)

### Duration
Four hours

### Audience
Cloud Security Team, Cloud Architects, Cloud Administrators, Exadata Cloud@Customer Administrators

### Responsibility
Customer, Implementation Partner

### Pre-requisites
OCI Tenancy Administrator Access

## Introduction

The safety of your Oracle Cloud Infrastructure (OCI) environment and your data is your first priority. To following steps help you to quickly implement measures that improve the safety of your OCI environment beyond the typical authentication measures.

## Overview

Following the Cloud Shared Security Model securing customer data and account access management requires your full attention and should be revisited constantly. This document shares best practices to improve your account security of your OCI environment.

## Your Account

When connecting to the OCI Console you’re required to authenticate yourself. It doesn’t matter whether you are a new user or a seasoned Cloud Account owner, your credentials are precious and should be stored safely, never reused nor shared with anyone else. At the end, you are responsible for the correct usage of your account, the credentials, and the related activities.

## Password Hygiene

Oracle highly recommends using a unique password that is hard to guess or to compromise. Best practices recommend using a password manager for password generation and storage. A good password manager stores its data on a device that you can take with you. Regular updates of the password manager’s store ensure easy recovery in case of data loss.

## Break Glass Team

To be able to manage your environment in case of emergencies, you should define a Break Glass Team of a few individuals with dedicated, non-shared, non-federated accounts. These individuals will be the only members of the Administrators group and should access the OCI environment only in case of emergencies.

## Multi-Factor Authentication

With multi-factor authentication a second security factor will be added for authentication and reduces the attack vector of passwords. Common practice is to enforce multi-factor authentication for every account. It is a must for the Break Glass Team, all the members of the Administrators, and other groups maintaining your environment.

## Adaptive Security		 

Apart from Password Hygiene and Multi-factor Authentication, Adaptive Security controls the user’s login behaviour like number of password failures (a possible indicator for password guessing), user location, etc. All these data points form a risk factor which might require additional authentication checks when too high.

## Budget Control

Before you continue, you should enable Budget Control with a small budget and a small Quota. This notifies you immediately when some unexpected or unauthorized usage happens in your environment. If your authorized usage increases, you can easily update the Budget Control to your needs.

## Daily Administration

For the best possible life cycle management of your OCI administrators, the OCI environment should be integrated with the existing Identity and Access Management system in place through Federation and User Provisioning. These accounts should be used for all daily administration activities.

## Cloud Guard

The earlier you start enabling Cloud Guard the quicker the benefit of it shows. Cloud Guard should be enabled for the root (topmost compartment) to cover all compartments whenever created without any reconfiguration in the future. With Threat Monitoring included, it will also highlight attacks trying to gain unauthorized access.

## Task Summary

1.	Setup Break Glass Team
2.	Password Hygiene and Handling
3.	[Enable Multi-factor Authentication](https://docs.oracle.com/en-us/iaas/Content/Security/Reference/iam_security_topic-IAM_MFA.htm)
4.	Enable Adaptive Security ([with Identity Domains](https://docs.oracle.com/en-us/iaas/Content/Identity/adaptivesecurity/overview.htm) or [without Identity Domains](https://docs.oracle.com/en/cloud/paas/identity-cloud/uaids/manage-adaptive-security-oracle-identity-cloud-service1.html))
5.	[Enable Budget Control](https://docs.oracle.com/en-us/iaas/Content/Billing/Concepts/budgetsoverview.htm#Budgets_Overview)
6.	Enable Federation for Daily Administration (examples for [Azure AD](https://docs.oracle.com/en-us/iaas/Content/Identity/tutorials/azure_ad/azure_ad_tutorials.htm#tutorials-azure-overview) or [OKTA](https://docs.oracle.com/en-us/iaas/Content/Identity/tutorials/okta/okta_tutorials.htm))
7.	[Enable Cloud Guard](https://docs.oracle.com/en-us/iaas/cloud-guard/home.htm)

#  Additional Resources

1.	[Securing Your Tenancy](https://docs.oracle.com/en-us/iaas/Content/Security/Tasks/securing_your_tenancy.htm)
2.	[Demystifying the Cloud Shared Responsibility Security Model](https://www.oracle.com/a/ocom/docs/cloud/oracle-ctr-2020-shared-responsibility.pdf)
3.	[Oracle and KPMG Cloud Threat Report 2020](https://www.oracle.com/a/ocom/docs/cloud/oracle-cloud-threat-report-2020.pdf)

1) Diehl, E. (2016). Law 10: Security Is Not a Product, Security Is a Process. In: Ten Laws for Security. Springer, Cham. https://doi.org/10.1007/978-3-319-42641-9_10
