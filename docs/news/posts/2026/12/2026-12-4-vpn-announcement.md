---
date: 2026-12-10T18:00:00-05:00
categories:
    - Maintenance
---

# VPN Access Requirement for Research Computing Services

<!-- markdownlint-disable MD046 -->
!!! note

    XIAS sponsors should add `https://vpn.ad.uab.edu` to XIAS site URIs, not `https://vpn.uab.edu`. This has been noted below
<!-- markdownlint-enable MD046 -->

Beginning Thursday evening, December 10, we will be implementing changes to how users access UAB RC computing and storage services as part of our ongoing efforts to strengthen security.

<!-- more -->

Recent cybersecurity incidents affecting higher education institutions have highlighted the risks associated with exposing critical computing infrastructure directly to the public internet. Restricting access to these resources will reduce our exposure to unauthorized access attempts, credential-based attacks, and the exploitation of potential security vulnerabilities. These changes are a proactive measure to better protect our users, their research data, and the availability of our services.

## Impact to UAB Users

UAB users will need to be connected to either the campus network or the university VPN to access these services. Users working remotely will need to establish a VPN connection before accessing any of the affected resources. Please follow the instructions at [UAB VPN](https://www.uab.edu/it/home/tech-solutions/network/vpn) if you have not used the VPN previously.

## Impact to External Collaborators (XIAS Accounts)

External collaborators with XIAS accounts will need to have their accounts enabled for VPN access to continue using UABRC services remotely.

**XIAS Sponsors**: Please add the `https://vpn.ad.uab.edu` URI to the list of approved URIs in your active XIAS projects.

**XIAS Users**: You will need to undergo identity verification through UAB IT before being granted access to the VPN. Please contact `askit@uab.edu` to set up a meeting. Meetings are performed over Zoom and government-issued photo ID is required. For international collaborators without a United States ID, a valid passport can be used for ID. After verification is complete, DUO authentication will be enabled, and you will be able to access the VPN and UABRC services.

## Affected Services

The following services will now be accessible via the UAB VPN. They will no longer be directly accessible from the public internet:

- Cheaha access via SSH: cheaha.rc.uab.edu
- Cheaha access via Open OnDemand: rc.uab.edu
- S3 object storage: s3.lts.rc.uab.edu
- XNAT: xnat.rc.uab.edu

## Unaffected Services

The following services will NOT be affected by the changes to the firewall rules at this time:

- UAB Cloud servers with campus firewall exceptions
- Globus collections and transfers

## Preparing for This Change

We encourage users to prepare for this transition by ensuring they have access to the university VPN and reviewing any existing workflows, scripts, or automated data transfers that rely on direct access to our services from outside the campus network.

If you have any questions, please contact us at `support@listserv.uab.edu`. Thank you for your understanding and cooperation as we implement these security improvements.
