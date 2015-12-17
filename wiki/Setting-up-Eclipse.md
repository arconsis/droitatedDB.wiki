Create a standard Android project within Eclipse. After the project is created download the jars for the droitatedDB API and the droitatedDB processor from the Download section.

Now you should create a new directory within your project, that will contain the droitatedDB processor jar, as compile time library. Copy the jar into the newly created directory. The droitatedDB API jar has to be placed into the libs directory, because it is needed during runtime.

If you are done copying the jars to the correct location, open the project properties. Navigate to _Java compiler_ → _Annotation Processing_. Check the option to _Enable project specific settings_ and after that check _Enable annotation processing_. You can change the generated source directory if you like, but it is not necessary.

In the Processor options add a new key _manifest_ and specify the path to the _AndroidManifest.xml_ as value.

Open the Annotation Processing menu item and go to _Factory Path_ and _Enable project specific settings_ as well. As a last step for the setup you now have to add the droitatedDB processor jar to the Factory Path. Click _Add JARs..._ and locate the folder were you replaced the jar into. Select the jar and press OK. Apply the changes and you have successfully set up your project to use the droitatedDB for Android.

