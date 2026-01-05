
# Azure Databricks Learning Materials

This repository contains hands-on learning materials and sample notebooks for **Azure Databricks**, designed to help you learn and practice various Databricks concepts and Azure integrations.

## Overview

Azure Databricks is a unified analytics platform built on Apache Spark that accelerates innovation by bringing together data science, data engineering, and business intelligence. This repository provides comprehensive learning resources organized by topic, including:

- **Data Engineering** - ETL pipelines, Delta Lake, and structured streaming
- **Data Science & Machine Learning** - ML model training, deployment, and MLflow
- **Azure Integrations** - Working with Azure services like Azure ML, Synapse Analytics, and Data Factory
- **Advanced Topics** - User-defined functions, hyperparameter tuning, and CI/CD practices

## Repository Structure

The repository is organized into the following directories:

### Learning Modules

- **`data-engineering/`** - Comprehensive data engineering tutorials covering:
  - Introduction to Azure Databricks
  - Reading and writing data
  - DataFrames operations and advanced methods
  - Delta Lake architecture and implementation
  - Structured streaming
  - Security and data protection
  - Integration with Azure Data Factory
  - CI/CD with Azure DevOps
  - Materialized views

- **`data-science/`** - Data science and machine learning notebooks:
  - Machine learning fundamentals
  - Training ML models
  - Deep learning
  - User-defined functions
  - Azure Machine Learning deployment

- **`ml/`** - Machine learning labs and exercises
- **`ml-model/`** - ML model development and management
- **`mlflow/`** - MLflow integration for experiment tracking and model management
- **`hyperparameter/`** - Hyperparameter tuning techniques
- **`streaming/`** - Real-time data streaming with Databricks
- **`azure-ml/`** - Azure Machine Learning integration
- **`synapse/`** - Azure Synapse Analytics integration
- **`udf/`** - User-defined functions examples

### Infrastructure

- **`ARMTemplate/`** - Azure Resource Manager templates for deploying Databricks workspaces
  - `azuredeploy.json` - Template for creating Azure Databricks workspace
  - `azuredeploy.parameters.json` - Parameters file for deployment configuration

- **`images/`** - Supporting images and screenshots for documentation

## What are .dbc Files?

The learning materials in this repository are packaged as `.dbc` (Databricks Archive) files. These are compressed archive files that contain:
- Databricks notebooks (with code in Python, Scala, SQL, or R)
- Supporting files and resources
- Folder structures

`.dbc` files can be imported directly into your Azure Databricks workspace to access the full learning content.

## Getting Started

### Prerequisites

- An Azure subscription ([create a free account](https://azure.microsoft.com/free/))
- Basic knowledge of Python or Scala
- Familiarity with data processing concepts is helpful but not required

### Setup Instructions

1. **Deploy Azure Databricks Workspace**
   
   Use the provided ARM template to deploy a Databricks workspace:
   ```bash
   az deployment group create \
     --resource-group <your-resource-group> \
     --template-file ARMTemplate/azuredeploy.json \
     --parameters ARMTemplate/azuredeploy.parameters.json
   ```

2. **Import Learning Materials**
   
   - Navigate to your Azure Databricks workspace
   - Click on "Workspace" in the left sidebar
   - Right-click on your user folder or a desired location
   - Select "Import"
   - Choose the `.dbc` file you want to work with
   - Click "Import"

3. **Create a Cluster**
   
   - Click on "Compute" in the left sidebar
   - Click "Create Cluster"
   - Configure your cluster settings (start with default settings for learning)
   - Click "Create Cluster"

4. **Start Learning**
   
   - Open the imported notebooks
   - Attach them to your cluster
   - Run cells and follow along with the tutorials

## Learning Path

We recommend following this learning path:

1. **Start with Data Engineering basics** (`data-engineering/DBC/`)
   - 01-Introduction-to-Azure-Databricks
   - 03-Reading-and-writing-data-in-Azure-Databricks
   - 04-Working-With-Dataframes

2. **Progress to Advanced Topics**
   - Delta Lake and structured streaming
   - Security and data protection
   - Production workloads

3. **Explore Machine Learning** (`data-science/`, `ml/`, `mlflow/`)
   - ML fundamentals
   - Model training and deployment
   - MLflow integration

4. **Learn Azure Integrations** (`azure-ml/`, `synapse/`)
   - Azure Machine Learning
   - Azure Synapse Analytics
   - Azure Data Factory

## Additional Resources

- [Azure Databricks Documentation](https://docs.microsoft.com/azure/databricks/)
- [Microsoft Learn - Azure Databricks](https://docs.microsoft.com/learn/browse/?products=azure-databricks)
- [Databricks Academy](https://academy.databricks.com/)

## Contributing

This project welcomes contributions and suggestions.  Most contributions require you to agree to a
Contributor License Agreement (CLA) declaring that you have the right to, and actually do, grant us
the rights to use your contribution. For details, visit https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need to provide
a CLA and decorate the PR appropriately (e.g., status check, comment). Simply follow the instructions
provided by the bot. You will only need to do this once across all repos using our CLA.

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or
contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

# Legal Notices

Microsoft and any contributors grant you a license to the Microsoft documentation and other content
in this repository under the [Creative Commons Attribution 4.0 International Public License](https://creativecommons.org/licenses/by/4.0/legalcode),
see the [LICENSE](LICENSE) file, and grant you a license to any code in the repository under the [MIT License](https://opensource.org/licenses/MIT), see the
[LICENSE-CODE](LICENSE-CODE) file.

Microsoft, Windows, Microsoft Azure and/or other Microsoft products and services referenced in the documentation
may be either trademarks or registered trademarks of Microsoft in the United States and/or other countries.
The licenses for this project do not grant you rights to use any Microsoft names, logos, or trademarks.
Microsoft's general trademark guidelines can be found at http://go.microsoft.com/fwlink/?LinkID=254653.

Privacy information can be found at https://privacy.microsoft.com/en-us/

Microsoft and any contributors reserve all other rights, whether under their respective copyrights, patents,
or trademarks, whether by implication, estoppel or otherwise.
