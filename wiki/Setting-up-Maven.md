To use the datarobot for Android with Maven you need the following modification in your _pom.xml_

1. Specify the dependencies to datarobot

 ```XML
 <dependencies>
      <dependency>
         <groupId>com.arconsis.android.datarobot</groupId>
         <artifactId>datarobot.api</artifactId>
         <version>X.X.X</version>
      </dependency>
      <dependency>
         <groupId>com.arconsis.android.datarobot</groupId>
         <artifactId>datarobot.processor</artifactId>
         <version>X.X.X</version>
      </dependency>
      ... more dependencies ...
  <dependencies>
 ```

2. Configure the annotation processing in the `<builds>` section:

 ```XML
    <build>
      <plugins>
         <plugin>
            <artifactId>maven-compiler-plugin</artifactId>
            <version>3.1</version>
            <configuration>
               <source>1.6</source>
               <target>1.6</target>
               <!-- configuration for the annotation processor -->
               <annotationProcessors>
                  <annotationProcessor>com.arconsis.android.datarobot.processor.EntityAnnotationProcessor</annotationProcessor>
               </annotationProcessors>
               <!-- target directory for the generated sources -->
               <generatedSourcesDirectory>src/generated/java</generatedSourcesDirectory>
               <!-- define the manifest option for the annotation processor with the 
                    relative path to the AndroidManifest.xml -->
               <compilerArgs>
                  <arg>-Amanifest=your/path/to/AndroidManifest.xml</arg>
               </compilerArgs>
            </configuration>
         </plugin>
         ... more plugins ...
      </plugins>
   </build>
 ```