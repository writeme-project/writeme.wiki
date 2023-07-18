# Converter:

The Converter is responsible for extracting information from various sources, such as the configuration file, Git repository, and scanned files. It implements methods corresponding to each information source, returning a **ConverterOutput** struct containing the extracted data.

### ConverterOutput:
A struct representing the transformed information obtained from each source. Each instance of ConverterOutput encapsulates the specific data obtained from a config file or method used to gather information.

# Merger:

The Merger module handles the merging of multiple instances of ConverterOutput. It provides a user interface or decision-making mechanism to select and merge specific information from different ConverterOutput instances. The merged information is then forwarded for further processing.

# Assembler:

The Assembler module generates the final README file based on the merged information. It takes the merged data as input and constructs the desired README file structure, creating sections and content based on the merged information.

![image](https://github.com/writeme-project/writeme/assets/91274142/09a8f78c-0314-4873-8561-52a1e049516d)

This architecture and logic flow enable a modular design where each component performs a specific task, and data is passed from one stage to another in a structured manner. The ConverterOutput struct serves as an intermediate representation for each information source, which is then merged using the Merger module. Finally, the Assembler module takes the merged information to generate the README file.