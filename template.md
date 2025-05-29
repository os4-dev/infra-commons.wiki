[[Читати українською (View Ukrainian Version)|template (UA)]]

# Documentation Page Template

## 1. Purpose

This document, `template.md`, serves as a standardized template for creating new documentation pages for scripts within the `infra-commons` GitHub Wiki. Its primary goal is to ensure consistency in structure, style, and the type of information provided across all script documentation.

Using this template helps maintain a high quality of documentation, making it easier for users to understand and utilize the scripts in this project.

## 2. How to Use

To create documentation for a new script using this template:

1.  **Copy Content**: Copy the entire raw Markdown content of this `template.md` page (or `template-ua.md` for the Ukrainian version).
2.  **Create New File**: Create a new Markdown file in the GitHub Wiki. The filename should correspond to the script being documented (e.g., `your-new-script.md` for the English version, and `your-new-script-ua.md` for the Ukrainian version).
3.  **Paste Content**: Paste the copied Markdown into your new file.
4.  **Update Language Links**:
    * In `your-new-script.md`, ensure the link at the top points to the Ukrainian version: `[[Читати українською|your-new-script-ua]]`
    * In `your-new-script-ua.md`, ensure the link at the top points to the English version: `[[View English Version|your-new-script]]`
5.  **Fill Sections**: Populate each section of the template with specific details relevant to the script you are documenting. Refer to the "Structure of the Documentation Template" section below for guidance on what each section should contain.
6.  **Adhere to Formatting**: Follow the Markdown formatting guidelines, especially for code blocks.
7.  **Update Sidebar**: Add a link to your new documentation page(s) in the `_Sidebar.md` file to make it discoverable. Example:
    __text
    * [[your-new-script.sh|your-new-script]] - [[(UA)|your-new-script-ua]]
    text__

## 3. Structure of the Documentation Template

A script documentation page generated from this template should include the following sections. Adapt the content of each section according to the specifics of the documented script.

### 3.1. Purpose
* Clearly describe the script's objective and its role within the broader project (e.g., "Proxmox OS4DEV Scripts" collection).
* What problem does it solve? What is its main function?

### 3.2. Prerequisites
* Detail all requirements for the execution environment:
    * Operating System (e.g., Debian, Ubuntu with specific versions).
    * Shell (e.g., Bash).
    * Required user privileges (e.g., root, sudo access).
    * Necessary utilities and tools that must be installed (e.g., `curl`, `jq`, `qemu-img`, `ansible`).
    * Internet connection requirements.
    * Specific configurations or environments (e.g., Proxmox VE setup, access to specific APIs).
    * Dependencies on other scripts from this repository.

### 3.3. Architecture and Components
* Describe the overall logic of the script.
* Identify key functions, especially the main logic flow (e.g., in a `main()` function).
* Mention the sequence of operations or steps the script performs.
* List major external commands or APIs used by the script.
* If the script interacts with other components or systems, describe these interactions.

### 3.4. Usage - Command-line Options
* List all available command-line options (flags and parameters).
* For each option:
    * Specify its purpose.
    * Indicate possible values it can take.
    * Mention the default value, if any.
    * Specify if the option is mandatory or optional.

### 3.5. Examples
* Provide several representative examples of how to use the script. These should cover various common scenarios:
    * Interactive mode (if applicable).
    * Non-interactive mode with minimal required parameters.
    * Non-interactive mode with more advanced or specific parameters.
    * Usage of important flags or options.
* Ensure examples are clear, concise, and directly usable by copying and pasting (using the specified code block format).

### 3.6. Verification
* Suggest steps the user can take to verify that the script executed successfully and achieved the expected outcome.
* What to check? (e.g., created files, system status, output messages, VM status in Proxmox).
* Expected results or states after successful execution.

### 3.7. Original Script (if applicable)
* If the script is an adaptation or modification of an existing script from another source:
    * Provide a link to the original source (e.g., GitHub repository, Gist).
    * State the license of the original script.
    * Briefly mention key differences or modifications made in the adapted version (e.g., "Removed statistics reporting", "Adapted for Proxmox VE 8.x").

## 4. Markdown Formatting Guidelines

* **General Formatting**: Use standard Markdown elements for headings (`##`, `###`), lists (`*`, `1.`), bold text (`**text**`), italics (`*text*` or `_text_`), and links (`[link text](URL)`).
* **Wiki Links**: Use `[[Page Name]]` or `[[Link Text|Page Name]]` for internal Wiki links.
* **Code Blocks (CRITICAL)**:
    * All code examples, command snippets, configuration file contents, etc., must be enclosed in custom-formatted code blocks.
    * For Bash code:
        __bash
        echo "This is a Bash command"
        sudo apt update
        bash__
    * For Python code:
        __python
        print("Hello, Python!")
        def my_function():
            pass
        python__
    * For general text output or other languages (specify if needed, e.g., `yaml`, `json`, `text`):
        __text
        This is some generic text output.
        Or a configuration snippet.
        text__
    * Each line of code should be on a new line within these custom blocks.

This structured approach will ensure that all scripts are documented thoroughly and uniformly.
