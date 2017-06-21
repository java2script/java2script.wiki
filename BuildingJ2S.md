# Building Java2Script itself

If you just want to use Java2Script to run your Java code as JavaScript you don't need the information on this page. However if you want to build Java2Script itself, e.g. to contribute to its development this page gives describes how to setup you environment end actually build Java2Script.

## Get the Source Code

Clone the Java2Script git repository to your local machine (https://github.com/java2script/java2script.git)

## Import the projects into Eclipse

- Open Eclipse
- "File > Import... > General > Existing Projects into Workspace" 
- (The "Import" dialog opens)
- In "Select root directory:" select the java2script root directory (contains "demo", "incubator", "sources", "tests")
- Click "Finish"
- (The import will proceed)

## Close "uninteresting" projects

- In the Eclipse "Project Explorer" close the following projects:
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