# Welcome to the AQM-Workflow Wiki! #

This information is up to date as of February 5, 2024 and corresponds to tag [[47510ef](https://github.com/NOAA-EMC/AQM-Workflow/commit/47510efa500be81bd99ba28d2a6aba603ba89105)]. We are working on availability on the following machines: `WCOSS2` and `Gaea C6`. Currently, AQM-Workflow only works on `WCOSS2`. 


## Quick Start Guide ##

Note: If using Ecflow, have Xming or some other x window software loaded before opening your WCOSS2 terminal
 * ssh into ecflow node (Using -X for ecflow_ui) 
   ```
   ssh -X [ecflow node]
   ```

1. Clone the "**AQM-Workflow**" branch of the authoritative repository: 
   ```
   git clone https://github.com/NOAA-EMC/AQM-Workflow.git
   git submodule update --init --recursive
   ```
2. Load modules and set up Python
   Follow the instructions in GETTING_STARTED.md 
   ```
   cat GETTING_STARTED.md
   ```

3. Build the app, then setup & run the workflow:
   Once in ush/ follow the instructions in GETTING_STARTED.md
   ```
   cat GETTING_STARTED.md
   ```

   - Editing User Settings: 
      * set your ECF_HOST, this is the name of the ecflow node you're on
      * edit your group
      * edit your run type: 
           - nco is for running the full operational suite
           - test is for running one test cycle
           - user is customizable

  - Editing the run type yaml:
      * for 'test' run type, the yaml is test_aqm.yaml
      * for 'nco' run type, the yaml is nco_aqm.yaml
      * for 'user' run type, the yaml is user_aqm.yaml
      * set your user directory (user_dir) and package home (pack_home) based on examples in the yaml
      * set all requested variables 

  - Editing run_workflow.sh: 
      * Edit ecflow_client --begin /suite_name 
         -suite name will be 'test_aqm' for test run type
         -suite name will be 'user_aqm' for user run type
         -suite name will be 'nco_aqm' for nco run type
      * Before running run_workflow.sh, you can check your output.def file in /ecf/def
   
4. EcflowUI:
   * If you have never set up the EcflowUI on your machine before, you will need to set up the Manage Server tab under Servers on the top of the UI.
   Here is EcflowUI readthedocs: https://ecflow.readthedocs.io/en/5.14.1/ug/ecflow_ui/index.html#ecflow-ui 
   

#### THIS IS A WORK IN PROGRESS ####
Please understand this is not a finished version yet.
