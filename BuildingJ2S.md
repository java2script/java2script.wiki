_(Work in progress)_

# Building Java2Script itself

If you just want to use Java2Script to run your Java code as JavaScript you don't need the information on this page. However if you want to build Java2Script itself, e.g. to contribute to its development, this page describes how you can actually build Java2Script.

## Preparation
Make sure you have Eclipse 4.6.* or later installed (e.g. from [eclipse.org](http://www.eclipse.org) or its mirrors). 

We assume Eclipse is installed at `%ECLIPSE_HOME%` (e.g. `C:\eclipse`). For Mac OSX `%ECLIPSE_HOME%` refers to the `Contents/Eclipse` directory inside the application package.

## Install Java2Script Plugins

At ???FIXME??? you'll find the most current Java2Script plugins in a zip file. The file name contains the number of the matching Eclipse version, e.g. `j2s-eclipse-4.5.1-20151231` for Eclipse 4.5.1.

Expand that zip file. 

If you have installed earlier versions of Java2Script, please remove all `net.sf.j2s.*` files or folders from `%ECLIPSE_HOME%/plugins`.

Copy all files and folders from the expanded zip file into `%ECLIPSE_HOME%/plugins`. These are the files/folders to copy:

- `net.sf.j2s.ajax_2.0.0/`
- `net.sf.j2s.lib_2.0.0/`
- `net.sf.j2s.core_2.0.0.jar`
- `net.sf.j2s.ui_2.0.0.jar`

## Get the Java2Script Source Code

Clone the Java2Script Git repository to your local machine. (https://github.com/java2script/java2script.git)

## Import the projects into Eclipse

- Open Eclipse (4.6 or later)
- Create a new workspace for your work with Java2Script ("File > Switch Workspace > Other...") and go to the "Workbench".
- Import the Java2Script projects into the workspace:
  - Select "File > Import... > General > Existing Projects into Workspace"
  - (The "Import" dialog opens)
  - In "Select root directory:" select the java2script root directory from the cloned Git repository (contains "demo", "incubator", "sources", "tests")
  - In the "Projects" list uncheck the following projects
    - net.sf.j2s.doc.user-guide
    - net.sf.j2s.java.org.eclipse.core.commands
    - net.sf.j2s.java.org.eclipse.core.runtime
    - net.sf.j2s.java.org.eclipse.jface
    - net.sf.j2s.java.org.eclipse.osgi
    - net.sf.j2s.java.org.eclipse.swt
    - net.sf.j2s.java.org.eclipse.swt.laf
    - net.sf.j2s.test.ajax
    - net.sf.j2s.test.jface
    - net.sf.j2s.test.swt
    - org.eclipse.swt.examples
    - org.eclipse.swt.snippets
    - org.java2script.demo.gtalk
  - Click "Finish"
  - (The import will proceed.)
  - (After the build several problems are reported. We will take care about that soon.)

## Make Eclipse report less warnings
- In "Eclipse > Preferences..." select "Java > Compiler > Errors/Warnings"
- Change the severity level of the following problems from "Warning" to "Ignore":
  - "Potential programming problems > Serializable class without serialVersionUID"
  - "Deprecated and restricted API > Deprecated API" 
  - "Deprecated and restricted API > Discouraged reference (access rules)" 
  - "Unnecessary Code > Unused import"
  - "Generic types > Unchecked generic type operation"
  - "Generic types > Usage of a raw type"
- Click "OK" to confirm the changes
- (A dialog "Error/Warnings Settings Changed" appears)
- Click "Yes" to start a full build with the new settings.

## Start Developing
...