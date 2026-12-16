---
lab:
  title: Exercise 01 - Configuring Microsoft Defender for Cloud Enhanced Security Features for Servers
  module: Module 02 - Enable Defender for Cloud on Your Azure Subscription
  description: The main goal of this exercise is to provide hands-on experience in configuring and enabling Microsoft Defender for Servers Plan 2 within an Azure subscription. This will allow you to monitor and protect your cloud resources against security threats.
  duration: 5 minutes
  level: 200
  islab: true
  primarytopics:
    - Azure
    - Microsoft Defender
    - Microsoft Defender for Cloud
---

>**Note**: To complete this lab, you will need an [Azure subscription.](https://azure.microsoft.com/en-us/free/?azure-portal=true) in which you have administrative access. 


The main goal of this exercise is to provide hands-on experience in configuring and enabling Microsoft Defender for Servers Plan 2 within an Azure subscription. This will allow you to monitor and protect your cloud resources against security threats. 

---

## Skilling tasks

- Configuring Microsoft Defender for Cloud Enhanced Security Features for Servers
  
- Review the ehanced security features for Microsoft Defender for Servers Plan 2

### Estimated Lab Duration: 5 minutes

## Exercise instructions

### Configuring Microsoft Defender for Cloud Enhanced Security Features for Servers

1.  Start a browser session and sign-in to the **Azure portal** at `https://portal.azure.com/`.       

1. In the **Azure portal**, enter **`Microsoft Defender for Cloud`** in the search bar at the top of the page, then select **Microsoft Defender for Cloud** from the search results.

1. In **Microsoft Defender for Cloud** page, expand **Management** in the left navigation menu and select **Environment settings**.

1. Select **Expand all**, then select your **subscription** to view its details.

    ![image](https://github.com/user-attachments/assets/3b25dd82-e09e-4f8a-b85e-c9bc6c4bd488)
   
1. In the **Settings** blade, under **Defender plans**, expand **Cloud Workload Protection (CWP)**.

1. From the **Cloud Workload Protection (CWP) Plan** list, select **Servers**. On the right side of the page, change the **Status** from **Off** to **On**, then select **Save**.

1. To review the details of **Microsoft Defender for Servers Plan 2**, select **Change plan >**.

    Note: Enabling the Cloud Workload Protection (CWP) Servers plan from Off to On enables Microsoft Defender for Servers Plan 2.
 
    ![image](https://github.com/user-attachments/assets/de434a75-345a-4023-83f1-fa53fcb5f288)
   
    > **Results**: You have enabled Microsoft Defender for Servers Plan 2 on your subscription.
