# Welcome to the AQM-Workflow Wiki! #

This information is up to date as of Dec. 2, 2024 and corresponds to tag [dc1236c](https://github.com/NOAA-EMC/AQM-Workflow/commit/dc1236c4a4ab54d07c6c72a9a97902b807ac2ea1). We are working on making this available on `Hera`, `WCOSS2`, and `Gaea C6`.


## Quick Start Guide ##

1. Clone the "**AQM-Workflow**" branch of the authoritative repository: 
   ```
   git clone -b develop https://github.com/NOAA-EMC/AQM-Workflow.git
   cd sorc
   ```

2. Build the app:
   - Air Quality Modeling (coupled):
   ```
   ./app_build.sh -a=ATMAQ -p=<machine_name> (hera, wcoss2, gaeac6)
   ```

#### THIS IS A WORK IN PROGRESS ####
Please understand this is not a finished version yet.
