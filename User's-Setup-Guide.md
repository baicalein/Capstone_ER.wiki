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



# Review Below information at a later time 
## Langgraph Setup
 
1.  look at trace stores and previous runs
2.  make an account
 
## Common Errors and How to Fix
 
1.  look at trace stores and previous runs
2.  make an account