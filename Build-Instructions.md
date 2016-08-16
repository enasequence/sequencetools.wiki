SequenceTools project is tested to build on Java 6 and above. It uses gradle as its build system, and should run on gradle 1.12 and above.

# Prerequisites:

[Git Client] (http://git-scm.com/)

[java 1.6 or higher] (http://www.oracle.com/us/technologies/java/index.html)

[Gradle](https://docs.gradle.org/current/userguide/installation.html)

# Instructions :

### Check out the project using a normal Git clone command:

`git clone https://github.com/enasequence/sequencetools.git`

### Build the project using following commands :

`cd sequencetools`

`gradlew build`

### After build successful, Jar files should be located at :

`sequencetools\embl-api-ff\build\libs`

`sequencetools\embl-api-core\build\libs`

`sequencetools\embl-api-validator\build\libs `

"embl-api-validator<version>.jar" is an executable jar, which can be used to validate flat files.

### Validator Execution

`java -jar embl-api-validator-<version>.jar -r <File Name>`

### Use '-help' to get more options to execute validator

`java -jar embl-api-validator-<version>.jar -help`


More validator execution instructions are given [Here] (http://www.ebi.ac.uk/ena/software/flat-file-validator)

 
