Here goes all the info on upgrade...
* Intro: what is **upgrade issue, upgrade projects, maintenance**

# Pipes and Projects
The Upgrade Services Team deal with tickets from the following pipes:

## 1. Upgrade Projects

When clients wish to upgrade their modules to a newer version of Odoo, a ticket is created for them in this pipe.

## 2. Upgrade Issues

After an Upgrade project is completed, clients may encounter bugs with their upgraded modules. These issues are reported here.

### Rolling Release

Rolling release upgrades refer to a new upgrade method where client databases are upgraded automatically to the next version. The Upgrade Services team is responsible for dealing with issues blocking the upgrades.

## 3. Maintenance / Help
Clients who pay for the maintenance of their custom modules can report issues with them, and a Maintenance ticket will be opened. 
***
To learn more about Maintenance tickets, please refer to the [Upgrade and Maintanance Team Project Assignment Priorities document](https://docs.google.com/document/d/1amLZDlD0Mb5TgH96ALPNNzfTjJdVHDEeBggVsZ2MKCg/edit#heading=h.ir24okkxpy2). Here you can find the details to look for before assigning yourself to a ticket to work on.

# Step by Step Processes

## Getting started with Upgrade Projects

Generally, the steps to upgrade a module to a newer version are the following:

1. Find the code for the modules to be upgraded
2. Gather as much information about the project as you can
* * How does it work, both functionally and technically?
* * What has changed in newer versions?
3. Make module installable on a database with the target version
* * Are there any missing fields in models?
* * Can you find and open existing views?
* * Do the templates resemble the original ones?
* * **Does the module work as closely as possible as it did in the previous version?**
4. Prepare for the final migration of the production database, and stay available for any issues that might arise.

This process is explained in more detail in the [official PSUS Upgrade Process [Technical] document.](https://odoo-ps.github.io/psus-process/docs/project/maintenance/upgrade-process-technical#step-by-step-process).

# Tips and tricks
## General
## Upgrade Issues
### RR

## Upgrade Projects
## Maintenance