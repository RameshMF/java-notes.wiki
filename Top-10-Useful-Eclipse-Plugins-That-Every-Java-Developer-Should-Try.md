

## 1. PMD 
PMD is a static source code analyzer. It finds common programming flaws like unused variables, empty catch blocks, unnecessary object creation, and so forth. It’s mainly concerned with Java and Apex, but supports six other languages.
PMD is widely used with build process using maven, gradle or ant.

Website:https://pmd.github.io/pmd-6.5.0/
GitHub Repository:https://github.com/pmd/pmd
Maven PMD Plugin
pmd-eclipse-plugin:https://marketplace.eclipse.org/content/pmd-eclipse-plugin

## 2. FindBugs or SpotBugs
FindBugs is an open source project for a static analysis of the Java bytecode to identify potential software bugs. Findbugs provides early feedback about potential errors in the code. This helps the developer to access these problems early in the development phase.

SpotBugs is a program which uses static analysis to look for bugs in Java code. It is free software, distributed under the terms of the GNU Lesser General Public License.

SpotBugs is the spiritual successor of FindBugs, carrying on from the point where it left off with support of its community. Please check official manual site for details.

SpotBugs requires JRE (or JDK) 1.8.0 or later to run. However, it can analyze programs compiled for any version of Java, from 1.0 to 1.9.

SpotBugs can be used standalone and through several integrations, including:
* Ant
* Maven
* Gradle
* Eclipse

FindBugs (as a project) is dead, but development continues under a new name: SpotBugs.
https://spotbugs.github.io/
https://marketplace.eclipse.org/content/spotbugs-eclipse-plugin

## SonarLint 
SonarLint is an IDE extension that helps you detect and fix quality issues as you write code. 
Like a spell checker, SonarLint squiggles flaws so that they can be fixed before committing code.

https://marketplace.eclipse.org/content/sonarlint
https://www.sonarlint.org/
https://www.sonarlint.org/eclipse/

## Checkstyle 
Checkstyle is an Open Source development tool to help you ensure that your Java code adheres to a set of coding standards. Checkstyle does this by inspecting your Java source code and pointing out items that deviate from a defined set of coding rules.
The Checkstyle Plugin (eclipse-cs) integrates the well-known source code analyzer Checkstyle into the Eclipse IDE.
https://marketplace.eclipse.org/content/checkstyle-plug
http://checkstyle.org/eclipse-cs


