Create a standard Android project within Eclipse. After the project is created download the jars for the droitatedDB API and the droitatedDB processor from the Download section.

Now you should create a new directory within your project, that will contains the droitatedDB processor jar, as compile time library. Copy the jar into the newly created directory. The droitatedDB API jar has to be placed into the libs directory, because it is needed during runtime.

If you have copied the jar file, open the _Preferences_ Dialog and go to the section _Compiler_ → _Annotation Processors_ and enable annotation processing for your project. Select the droitatedDB processor jar with the _processor path_ option and define the _Production sources directory_ and the _Test sources directory. 
Add in the table _Annotation Processors_ a row wtih the content `org.droitatedDB.processor.EntityAnnotationProcessor` and in the table _Annotation Processors options_ an option `manifest` with the path to your _AndroidManifest.xml_ file as value.

After you pressed ok the setup for droitatedDB is complete.