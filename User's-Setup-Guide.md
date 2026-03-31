# Quick Start Guide
## Getting Accustomed to the Project
 
1.  readme on main page 
2.  review previous meeting files 
3.  review final project submission documentation
 
## Running the Code

1. Download or clone the files to your device 
1. In your coding platform (VSCode/Jupyter Notebook), open a terminal window.
2. Using the libraries in requirements.txt, make sure these are all downloaded to your coding platform.
   2a. Examples for Windows Installation: py -m pip install python-dotenv, py -m pip install langchain_openai
   2b. Examples for Linux/Mac Installation: ...
3. In the fhir_server folder within this repo use the Readme file and follow the instructions provided to connect to the HAPI Server.
   3a. If the code provided is not successfully run within your terminal, please use the references provided in that Readme file for assistance.
4. Connect to Docker and the HAPI server
   4a. Run the following code together in the terminal (update Readme): docker pull hapiproject/hapi:latest docker run -p 8080:8080 hapiproject/hapi:latest
5. Load the data into HAPI server using the steps found in the validation_pipeline Readme.
   5a. (update Readme) If the code provided is unable to run, it may need to be altered to be on one line rather than broke out into several within the terminal.
   5b. When running this code, ensure the path is to the location of the data. (FHIR_updated-2-22-26)
   5c. run the missing_resource_analyzer.py in the terminal
   5d. Run the clean_load_fhir_dataset.py in the terminal
6. Connect to MCP server
   6a. Use the Readme file within the mcp_client folder and follow the instructions there
      6a1. Review curl line due to security popup
      6a2. Clarify in readme to update touch .env as linux specific and new-item .env for Windows
7. Create another new terminal.
8. Create a new .env file using the format from the Readme on the home page in the Architecture section.
9. RUn the run_er_snapshot.py as py run_er_snapshot.py in the terminal
   9a. If errors occur despite the packages being installed, move this file out of the notebooks folder to the main page

## System Setup and Execution Guide

This guide provides the necessary steps to deploy the local environment and run the ER Snapshot Agent. 

1. Repository Initialization
* Clone or download the project files to your local machine. Open the project root directory in your preferred IDE, such as VS Code or JupyterLab.
2. Environment Configuration
* Open a terminal window within your coding environment and install the required dependencies. It is recommended to use a virtual environment for this project.
  * Windows Installation: py -m pip install -r requirements.txt
  * macOS and Linux Installation: python3 -m pip install -r requirements.txt
3. HAPI FHIR Server Deployment
* The system requires a running HAPI FHIR server to manage clinical resources. Ensure Docker is installed and running on your system.
* Execute the following commands in your terminal to pull the latest image and start the container:
  * docker pull hapiproject/hapi:latest
  * docker run -p 8080:8080 hapiproject/hapi:latest
* Verify the connection by following the detailed connection instructions located in the fhir_server directory.
4. Data Ingestion and Validation
* Once the server is active, you must load the synthetic FHIR dataset into the HAPI environment.
* Navigate to the validation_pipeline directory and ensure your data path is correctly pointed to the FHIR_updated-2-22-26 folder. Run the analysis tool to identify missing references, then execute the cleaning and loading script:
  * python missing_resource_analyzer.py
  * python clean_load_fhir_dataset.py
    * Note: If the code does not run successfully, ensure the command is entered as a single line in your terminal rather than being broken out into several lines.
5. MCP Server Connectivity
* The Model Context Protocol (MCP) acts as the bridge between the orchestration layer and the FHIR resources. Navigate to the mcp_client folder and follow the specific configuration instructions provided in the local Readme file.
6. Application Configuration
* Create a .env file in the project root directory to store your credentials. Refer to the template provided in the Architecture section of the main page for the required format.
  * Windows: new-item .env
  * macOS and Linux: touch .env
7. Running the ER Snapshot Agent
* Open a new terminal window to execute the agent: python run_er_snapshot.py
  * Note: If errors occur despite the packages being installed, move this file out of the notebooks folder to the main project directory to resolve potential pathing issues.

## Documentation Maintenance and README Updates
* Command Formatting: Update the fhir_server README to consolidate the Docker pull and run commands into a single executable block.
* Troubleshooting Documentation: Add a note to the validation_pipeline README regarding command line formatting to ensure users know when to condense multi line commands.
* OS Specific Instructions: Standardize the .env creation instructions to include both touch for Linux and new-item for Windows.
* Security Review: Review the curl commands in the MCP client documentation to clarify steps for handling security popups.
* File Pathing: Clarify in the documentation that run_er_snapshot.py should be moved to the main directory if pathing errors persist in notebook environments.

# Review Below information at a later time 
## Langgraph Setup
 
1.  look at trace stores and previous runs
2.  make an account
 
## Common Errors and How to Fix
 
1.  look at trace stores and previous runs
2.  make an account
