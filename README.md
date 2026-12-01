\# ParaBank Customer Loan Automation



\## 1. Project Overview



The \*\*ParaBank Customer Loan Automation\*\* project is a UiPath RPA solution designed to automate customer loan-related processes using a structured, modular workflow.



The project is organized into reusable workflows, framework components, configuration files, input data, and test workflows to support maintainability and easier review.



\## 2. Technology



\- UiPath Studio

\- UiPath Workflow Automation

\- Excel-based configuration

\- CSV input data

\- Reusable XAML workflows



\## 3. Project Structure



| Folder / File | Purpose |

|---|---|

| `Main.xaml` | Main automation entry point |

| `Framework/` | Reusable framework workflows |

| `ParaBank/` | Customer loan and ParaBank-specific workflows |

| `Common/` | Shared utility and reporting workflows |

| `Data/` | Configuration and input data |

| `Tests/` | Test workflows |

| `Documentation/` | Project documentation |

| `Exceptions\_Screenshots/` | Exception screenshots |

| `project.json` | UiPath project metadata |

| `project.uiproject` | UiPath Studio project file |

| `Data/Config.xlsx` | Automation configuration |



\## 4. Prerequisites



Before running the project, make sure you have:



\- UiPath Studio installed.

\- Access to the required ParaBank application or test environment.

\- The project dependencies available through UiPath Studio.

\- The required input and configuration files.



\## 5. Download and Setup



1\. Open the GitHub repository:

&#x20;  https://github.com/GETURCODE/ParaBank-CustomerLoan-Automation

2\. Select \*\*Code → Download ZIP\*\*, or clone the repository.

3\. Extract the downloaded ZIP file.

4\. Open UiPath Studio.

5\. Open the `project.uiproject` file from the extracted project folder.

6\. Allow UiPath Studio to restore the required dependencies.

7\. Review `Data/Config.xlsx` and confirm the configuration values.

8\. Verify that the required input files and application access are available.



\## 6. Running the Automation



1\. Open the project in UiPath Studio.

2\. Review the configuration and input files.

3\. Confirm that the ParaBank application or test environment is accessible.

4\. Open `Main.xaml`.

5\. Run the workflow from UiPath Studio.

6\. Review the execution results and generated reports.



\## 7. Testing



The `Tests/` folder contains test workflows, including:



\- Customer data quality testing

\- USD-to-EUR exchange-rate testing

\- Selector smoke testing



\## 8. Exception Handling and Reporting



The project includes dedicated exception screenshot storage and reusable reporting workflows under `Common/Reporting/`.



These components support troubleshooting and execution review.



\## 9. Configuration and Security



\- Review `Data/Config.xlsx` before execution.

\- Use appropriate environment-specific configuration values.

\- Configure any required credentials locally and securely.

\- Do not commit passwords, tokens, or sensitive customer information to GitHub.

\- Use synthetic sample data when reviewing or testing this repository.



\## 10. Important Notes



This repository contains the UiPath project files and supporting folders required for project review.



Execution may require dependency restoration, environment-specific configuration, and access to the target application. The project should be validated in the reviewer's local UiPath Studio environment before execution.



\---



\*\*Repository:\*\* https://github.com/GETURCODE/ParaBank-CustomerLoan-Automation



\*\*Project:\*\* ParaBank Customer Loan Automation



\*\*Platform:\*\* UiPath Studio

