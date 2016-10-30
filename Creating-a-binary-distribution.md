<a name="Top"></a>
# Page content
* Instructions

## Instructions
If you want to create a binary executable of the Siebog project you first need to download a clean WildFly installation. Download and unpack the [Siebog binaries](Run-Siebog#Binaries), copy the "Wildfly 9.x" folder into the root folder of Siebog, on the same level as the "siebog", "dnars", "dnars-web" and "TestAgent" folders. Rename this folder to "wildfly-base".

After that run the "dist" task in the Ant build.xml file. This will generate a "dist" folder which contains the binaries.