# Next
TBD

# 0.23.0 - [2021-07-07] - Report input groups and flat file export
Report
- Input groups by regular expression
- Output export
  - file path pattern
  - format: csv/tsv
  - compression: none/gz/zip
- Filter preview enable/disable

Shell / Launcher
- Specify JVM arguments that are passed to the process on a per-project basis
- Reduce memory footprint by not holding downloaded files in memory
- New slogan

# 0.22.0 [2021-05-06] - External plugins for custom Report data types
Plugin
- Lookup and load external JAR file

Report
- Plugin-based Data Types and Formats
- File browser UI improvements
- Multi-stage processing pipeline
- Handle processing errors

Web
- Improve performance by applying model changes in the browser and server in parallel
- Defer JS loading for faster startup

Project
- Pre-configured code generation

Backend
- Kotlin 1.5 / Java 16 / Gradle 7 / Chrome 90
- Consolidated cross-module dependency definitions


# 0.21.0 [2021-02-21] - File browser for Report input selection
Report
- File browser UI
- Input file selection
- Record field number parsing in pipeline
- Text file support (in addition to CSV and TSV)
- Calculated column expression improvements (more operator overloads)
- Refactoring, performance optimizations, and bug fixes


# 0.20.0 [2021-01-13] - Calculated columns and performance
Report
- Calculated columns using Kotlin as the expression language
- Performance optimization with pipeline (up to 600 MB/s): read -> decode -> tokenize -> parse -> calculate columns -> filter -> summary / output


# 0.19.0 [2020-12-02] - /Minimum viable product/ Report usability and performance
In this release, Reports are viable for use, with filtering and pivoting functionality for unlimited amounts of data.

Project
- Remove separate "Index" action, combine it with unified "Run"
- Add save-as and download actions
- Pipeline for reading in parallel with processing
- CSV reading optimization with allocation-free parser
- Sparse pivot table optimization with bloom filter

Launcher
- Bugfix AppBar scrolling with long project list

Shell
- Proxy support for large file downloads

# 0.18.0 [2020-11-21] - Real time Report preview, pivot bugfix
Project
- Real-time Report preview (pivot and filter)
- Save-as for Report outputs
- Pivot bugfix


# 0.17.0 [2020-10-20] - Basic Pivot Tables
Project
- Pivot table: rows values ui
- Pivot table rows: unlimited number of (stored externally on hard disk, not in-memory)
- Pivot table values: sum/min/max/count/average with high precision (double-double)


# 0.16.0 [2020-09-29] - Data Filtering Improvements Round 2
Project
- Data processing UI with flow metaphor
- Text area for editing filter values
- Filter type: Require vs Exclude
- Filtering support for numeric and free-form text columns


# 0.15.0 [2020-06-29] - Data Filtering Improvements
Project
- Incremental view of column index summary
- Real-time filtering and indexing progress with ability to cancel


# 0.14.1 [2020-05-20] - Basic Data Filtering
Project
- Data Filter document
- Directory scan
- Column value summary
- Data filtering


# 0.13.0 [2020-04-30] - Invoke scripts from scripts, and upgrade build system
Project
- Invoke Script, with stack frame

Technical
- Upgrade to JDK 14 and Kotlin 1.3.72
- Upgrade to Gradle 6.3 with Kotlin DSL
- Switch to multiplatform project, without Yarn package.json
- Use code generation for multiplatform reflection, allows for Dead Code Elimination (DCE) in JavaScript


# 0.12.0 [2020-01-22] - FizzBuzz in Script with Mapping of Number Range

Project
- Added Number Range
- Added Mapping for list iteration
- Improved UI for 'If' branches

Lib
- Running and refactoring in the presence of errors


# 0.11.0 [2019-12-02] - Browser action target selection & performance improvement
Project
- Browser action target type selection
- Support for visually identifying locations in a webpage

Lib
- Performance improvement via notation caching
- Metadata reference inheritance
- Document rename refactoring adjusts top-level object references


# 0.10.0 [2019-10-07] - Visual Feature with screenshot crop management
Project
- Take screenshot
- Crop image
- Save / list / delete image crops

Shell
- Post request proxy

Lib
- Directory-based documents with binary resource


# 0.9.0 [2019-08-27] - Conditional execution in Script with "If" statement branches
Project
- Script "If" statement with conditionally executed sub-branches
- Script steps: Literal number / Divisibility check / Logical AND / Previous value


# 0.8.0 [2019-07-21] - Improved Graph UI & Simple Script "If" Statement
Project
- Graph UI with full state visualization, including in-flight message flow
- Script "If" statement, with ability to select one of two values based on a "True or false" value


# 0.7.1 [2019-06-17] - Fizz Buzz Dataflow Graph
Project
- Fizz Buzz works in the dataflow graph document: https://en.wikipedia.org/wiki/Fizz_buzz#Programming
- Pipes to connect data flow processors
- Multiple input support for merging incoming data
- New flows: display messages, append text, select last, replace with text


# 0.6.0 [2019-05-27] - Simple Dataflow and System Tray Icon
Shell
- Logo in window icon
- System tray icon with "hide when minimized"

Project
- Simple dataflow graph with:
  - Number range source
  - Divisibility filter
  - Message count


# 0.5.0 [2019-04-10] - Sidebar with documents and Query document type
Shell
- New logo

Launcher
- Navigation with tabs
- Icons in New Project page
- Info icon for Name in Create New section

Project
- Sidebar with file tree
- Script and Query file types
- Dynamic toolbar with tabs
- Hover options menu
- Improved colour scheme


# 0.4.0 [2019-02-27] - More usability and Chrome extensions
Shell
- Added some notes to initial UI
- Improved error handling
- Added support for Gradle wrapper without JAVA_HOME

Launcher
- Separate project creation screen
- Default project name with timestamp
- Improved error messages
- Button icons
- Fixed project type selection dropdown clipping
- Project type title and description

Project
- Improved action colour scheme
- Run action by clicking on title, or edit with pencil icon
- Floating action button (FAB) for run/pause/reset controls
- Take screenshot after browser action
- Chrome extensions support
- Loading indicator


# 0.3.2 [2018-12-17] - Usability improvements and Windows support
Shell
- Logo
- Windows support
- Loading indicator
- Button to open in browser
- Centre on screen

Launcher
- Windows support
- Run project loading indicator
- Improved error handling

Project
- Action creation toolbar
- Automatic action name management
- Action UI streamline
- Execution model to server
- Disable Chrome's useAutomationExtension, which is not allowed in some corporate PCs

Common
- Accept self-signed certificate, useful for corporate networks
- Log file


# 0.2.0 [2018-10-25] - Basic CRUD and usability
- Material design
- Startup screen
- Project Import
- Project Remove/Delete
- Action icon and description
- Click to edit action name
- Parameter editor auto-save
- Factored out Execution Loop
- Basic error handling


# 0.1.1 [2018-07-06] - Technology proof-of-concept
- Browser automation: open/navigate/click/close
- UI: interactive execution of steps
- Launcher: create/start/stop project process