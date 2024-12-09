Tätä voi käyttää testi WWW-sivujen kanssa


In Robot Framework, you can use the `${CURDIR}` variable to construct an absolute path from a relative one. `${CURDIR}` represents the directory where the test file is located. Combine it with other keywords to construct the file path dynamically.

Here’s an example:

### Example
```robot
*** Settings ***
Library           SeleniumLibrary

*** Variables ***
${RELATIVE PATH}    ../static_pages/2_2_2_A_Quiz-Tehtävät/2_2_2_1_b_Arvioijan raportti _ Testaus Flip 2 _ Lapinkampus Moodle.htm

*** Test Cases ***
Open Local File Using Relative Path
    # Convert the relative path to an absolute path
    ${ABSOLUTE PATH}=    Evaluate    os.path.abspath(os.path.join('${CURDIR}', '${RELATIVE PATH}'))    modules=os
    ${FILE URL}=         Create File URL    ${ABSOLUTE PATH}

    # Open the file URL in the browser
    Open Browser    ${FILE URL}    Chrome
    Maximize Browser Window

*** Keywords ***
Create File URL
    [Arguments]    ${file_path}
    ${url}=    Set Variable    file://${file_path}
    [Return]    ${url}
```

### Explanation:
1. **`${CURDIR}`**: Refers to the directory where the test suite file is located.
2. **`os.path.abspath` and `os.path.join`**: Use Python's `os` module via the `Evaluate` keyword to calculate the absolute path.
3. **Custom Keyword `Create File URL`**: Constructs a valid `file://` URL for the file.
4. **`Open Browser`**: Opens the constructed URL in the browser.

### Notes:
- Ensure the relative path is correct and resolves to a valid file.
- The `Evaluate` keyword requires the `os` module for path manipulation.
- Use the appropriate WebDriver for the `Open Browser` keyword (e.g., `Chrome`, `Firefox`).