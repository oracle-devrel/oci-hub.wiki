[![The Latest and Greatest in OCI - Episode 4, June 2023](https://github.com/oracle-devrel/oci-hub/assets/507743/29c9f7f7-c8bf-407c-a666-e64a709a2a09)](https://youtu.be/qseHgZ0eHlY)

​
## **1. yo**
​yo is a newly released  open source command-line client for managing OCI compute instances. It makes launching OCI instances as simple as telling your computer “yo, launch an instance”.
​
-   yo **hides** other people’s VMs from you, so you can just manage your own instances.
-   yo **doesn’t make you type** any more than you need. Compartment IDs, common shape configurations, etc can all be stored in your config. It really can be as simple as yo launch (or, for the lazier, yo la).
-   it lets you refer to your instances **by name**. You should never need to memorise an IP address again.
-   it aggressively **caches data** to make operations as quick as possible.
​

Article: [Yo! Let’s manage OCI instances like pros](https://medium.com/aws-tip/yo-lets-manage-oci-instances-like-pros-215e2a843866?source=your_stories_page-------------------------------------)
​
​
## **2. Macaron**
Macaron is a supply chain security analysis tool from Oracle Labs, which focuses on the build integrity of an artifact and the artifact dependencies.
​

Macaron defines concrete rules for protecting software integrity that can be checked for compliance requirements automatically. It provides a customisable checker platform that makes it easy to define checks that depend on each other.

​
Article: [Let’s get a taste of Macaron from Oracle Labs — performing SLSA checks with style](https://medium.com/@liana.lixandru/lets-get-a-taste-of-macaron-from-oracle-labs-performing-slsa-checks-with-style-ba48b3b858d3?source=your_stories_page-------------------------------------)
​
## **3. Compute - soft stop for instance pools and autoscaling, more settings for instance configurations**
The soft stop power action (ACPI shutdown and power on) is now available for instance pools and schedule-based autoscaling.
​
Soft stop sends a shutdown command to the operating system before powering off the instance.

​
For instance configurations, more of the settings that are available when you create a compute instance are now available when you create an instance configuration. Settings include volume encryption with a key that you manage and live migration preferences.
  
​
For more information, see [Stopping and Starting the Instances in an Instance Pool](https://docs.oracle.com/iaas/Content/Compute/Tasks/restartinginstancepool.htm) and [Autoscaling](https://docs.oracle.com/iaas/Content/Compute/Tasks/autoscalinginstancepools.htm).
​
## **4. Contextual Help Panels in the OCI Console**
Next, something to make browsing the OCI console a bit easier and more intuitive. The Console now includes contextually aware help panels that display product documentation. You can view these help panels by clicking relevant links from the Help menu.
​

Contextually aware help panels are available today for a limited set of workflows with new panels being added regularly. Localised panels are available in all the languages supported by OCI.
​
## **5. Speech (AI Services)**
Last but not least, let’s take a look at Speech. In case you aren’t aware of this service, you can use it to convert media files to readable text that's stored in JSON and SRT format.
​

Speech harnesses the power of spoken language enabling you to easily convert media files containing human speech into highly accurate text transcriptions. The service is an Oracle Cloud Infrastructure (OCI) native application that you can access using the Console, REST API, CLI, and SDK. In addition, you can use the Speech service in a [Data Science notebook session](https://docs.oracle.com/iaas/data-science/using/manage-notebook-sessions.htm).


Speech uses automatic speech recognition (ASR) technology to provide a grammatically correct transcription. Speech handles low-fidelity media recordings and transcribes challenging recordings such as meetings or call centers calls. Using Speech, you can turn files stored in Object Storage or a data asset into accurate, normalized, timestamped, and profanity-filtered text.

​
To learn more please visit: [https://docs.oracle.com/en-us/iaas/Content/speech/using/speech.htm](https://docs.oracle.com/en-us/iaas/Content/speech/using/speech.htm)

# Cool webinars

- **Automating Invoice Handling using OIC and AI Document Understanding Service** - [Register here](https://go.oracle.com/LP=136823?elqCampaignId=453586)


- **Interested in attending more Live Cloud Coaching events**, check this out: (https://bit.ly/FreeCloudCoachingEvents)

> Cloud Coaching Sessions are weekly training sessions covering all OCI services based on our customer's votes. For those of you who cannot attend, the sessions are recorded and :film_projector: shared afterward on the follow-up email and on Public Slack Workspace [OracleDevRel](https://join.slack.com/t/oracledevrel/shared_invite/zt-1fhydr6nm-Gpc26o8IyNnMJiiubJSBSQ).

<a href="https://trackgit.com">
<img src="https://us-central1-trackgit-analytics.cloudfunctions.net/token/ping/lje9sua5q4di2kitl4il" alt="trackgit-views" />
</a>