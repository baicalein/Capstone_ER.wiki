# Quick Start Guide

## System Setup and Execution Guide
This guide provides the necessary steps to deploy the local environment and run the ER Snapshot Agent.

1. **Repository Initialization:** Clone or download the project files to your local machine. Open the project root directory in your preferred IDE, such as VS Code or JupyterLab.
2. **Environment Configuration:** Open a terminal window within your coding environment and install the required dependencies. It is recommended to use a virtual environment for this project.
    * **Windows:** `py -m pip install -r requirements.txt`
    * **macOS/Linux:** `python3 -m pip install -r requirements.txt`
3. **HAPI FHIR Server Deployment:** Ensure Docker is installed and running, as the system requires a HAPI FHIR server to manage clinical resources. Execute the following commands to pull the latest image and start the container:
    * `docker pull hapiproject/hapi:latest`
    * `docker run -p 8080:8080 hapiproject/hapi:latest`
    * **Validation:** Verify the connection by following the detailed instructions located in the `fhir_server` directory.
4. **Data Ingestion and Validation:** Load the synthetic FHIR dataset into the HAPI environment once the server is active. Navigate to the `validation_pipeline` directory (inside the fhir_server folder), ensure your data path points to the `FHIR_updated-2-22-26` folder, and execute the following:
    * `python missing_resource_analyzer.py`
    * `python clean_load_fhir_dataset.py`
    * *Note: Ensure these commands are entered as a single continuous line in the terminal to prevent parsing errors.*
5. **MCP Server Connectivity:** Configure the Model Context Protocol (MCP) to bridge the orchestration layer and FHIR resources. Navigate to the `mcp_client` folder and follow the specific instructions provided in the local `README.md`.
6. **Application Configuration:** Create a `.env` file in the project root to store your credentials, using the template provided in the Architecture section on the main page Readme.
    * **Windows:** `new-item .env`
    * **macOS/Linux:** `touch .env`
7. **Running the ER Snapshot Agent:** Open a new terminal window to execute the agent using `python run_er_snapshot.py`. 
    * *Note: If pathing errors occur, ensure the execution script is located in the main project root rather than within the `notebooks` folder.*


# Repository Onboarding and Maintenance 

## Getting Accustomed to the Project
To begin contributing to the Clinical AI Agent, follow these steps to understand the current architecture and project history:

1. **Root Readme:** Review the `README.md` file on the main repository page for a high level overview of the secure scaffolding architecture.
2. **System Setup Guide:** Thoroughly read the "System Setup and Execution Guide" to understand the local deployment workflow for Docker and HAPI FHIR.
3. **Dependency Review:** Inspect the `requirements.txt` file to familiarize yourself with the libraries and packages utilized in the orchestration layer.
4. **Historical Documentation:** Review the previous progress reports and final project submission documentation to understand the project's evolution from its founding phase.

## LangSmith and LangGraph Setup
Monitoring and tracing the agent's logic is critical for clinical validation. Follow these steps to configure your environment:

1. **Account Registration:** Create a personal account on the LangSmith platform.
2. **Workspace Access:** Request access from the project lead to be added to the specific UVA Health LangSmith workspace. Note that a valid API key and workspace permission are required to log trace data.
3. **Environment Configuration:** Add your provided API key to the `.env` file in the project root to authenticate your local runs.
4. **Trace Analysis:** Explore previous runs in the trace store to understand how the agent navigates through the validation and snapshot generator nodes.

## Common Errors and How to Fix
Below are the most frequent technical issues identified during the end to end pipeline review:

1. **Import and Pathing Errors:** If the system fails to find local modules while running from a notebook, ensure the `run_er_snapshot.py` file is located in the main project directory rather than a subdirectory.
2. **Package Dependency Issues:** If "Module Not Found" errors occur, verify your virtual environment is active and re-run `pip install -r requirements.txt` to ensure all packages are updated.
3. **FHIR Server Connection:** If the agent cannot reach the FHIR resources, confirm that Docker is running and that the HAPI FHIR container is successfully mapped to port 8080.
4. **API Key Permission Errors:** If you encounter "403 Forbidden" or authentication errors when running the agent, verify that your account has been added to the relevant permissions list in the LangSmith workspace.
5. **CLI Formatting Errors:** When executing data ingestion scripts, ensure that long commands are entered as a single continuous line in the terminal to prevent shell parsing errors.

## Documentation Maintenance and README Updates
The following tasks are currently in progress to improve repository flow and onboarding:

* **Command Formatting:** Consolidate the Docker pull and run commands in the `fhir_server` README into a single executable code block for easier implementation.
* **Troubleshooting Documentation:** Add a specific note to the `validation_pipeline` README regarding command line formatting for multi line commands.
* **OS Specific Instructions:** Standardize the `.env` creation instructions across all sub-modules to include both `touch` for Linux and `new-item` for Windows.
* **Security Review:** Update the `mcp_client` documentation to address potential security popups or permission issues triggered by `curl` commands.
* **File Pathing:** Clarify throughout the documentation that the execution script should be moved to the root directory to resolve environment specific pathing errors.