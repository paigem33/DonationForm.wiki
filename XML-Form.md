## Using XML for the form:

1. Inside the `runtime` directory in the Moqui Framework, create a folder and give it a name, for this walkthrough our component will be called `DonationForm`. Add the following folders and file inside your newly made component folder:

    * `build`
    * `entity`
    * `screen`
    * `script`
    * `service`
    * `src`
    * `template`
    * `MoquiConf.xml`

2. Inside the `screen` folder, add the following:

    * an XML file - the name of this file must match the name of the folder below
    * a folder - the name of this folder must match the name of the file above 
    * within the folder you just made, create another XML file

    What we are doing here is setting up the process to mount a screen. What we will actually be able to see is the the last item you created - the XML file within the folder you added to the `screen` folder. That is what is known as the **subscreen**. In order to view a **subscreen**, you need a higher level screen to render it, and thats where the regular **screen** comes in to play. Here, our **screen** is the first item you created, the XML file. It is important to note that one screen can host many **subscreens**, such as header, body, and footer subscreens. TODO: add image showing the set up to make it clear which file/folder goes where.

3. In the XML file you just created, the **screen**, add the following code. Be sure you change `default-item="DonateForm"` to whatever you named your **subscreen**, but leave off the extension. 

```
<?xml version="1.0" encoding="UTF-8"?>
<screen require-authentication="false" standalone="true"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://moqui.org/xsd/xml-screen-2.1.xsd">
    <subscreens default-item="DonateForm" />
    <widgets>
        <subscreens-active/>
    </widgets>
</screen>
```


Here, you see how the top-level **screen** is calling and rendering the **subscreen**. Every top-level **screen** needs to have a `default-item` attribute within a `<subscreens/>` tag. In addition to listing a default item, you need to list the **subscreen** you want to be shown inside a `<subscreens-active/>` tag, and that tag must be in side a set of `<widgets>` tags in order to be rendered.

4. Inside your MoquiConf.xml file, add the following code. Make sure you update the `location="component://DonationForm/screen/GND-Donate.xml"` and `name="DonationForm"` to match your files.

```
    <?xml version="1.0" encoding="UTF-8" ?>
<!-- No copyright or license for configuration file, details here are not considered a creative work. -->
<moqui-conf
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://moqui.org/xsd/moqui-conf-2.1.xsd">
    <screen-facade>
        <screen location="component://webroot/screen/webroot/apps.xml">
            <subscreens-item name="DonationForm" menu-title="Donate" menu-index="2" location="component://DonationForm/screen/GND-Donate.xml" menu-include="Y"/> 
        </screen>
    </screen-facade>
</moqui-conf>
```

The location listed on the `<screen>` tag will be valid if it is the same as the example or if it is `component://webroot/screen/webroot.xml`. The `menu-title` and `menu-index` set what will show on the navigation, and what placement it will have. They are only necessary if the `menu-include` is set to 'true' or 'Y'.

5. Inside the file for your **subscreen**, in our case `DonateForm.xml`, add the following code. 

```
    <?xml version="1.0" encoding="UTF-8"?>

<screen require-authentication="false"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:noNamespaceSchemaLocation="http://moqui.org/xsd/xml-screen-2.1.xsd">

    <transition name="createPerson" require-session-token="false" require-authentication="anonymous-all">
    <log message="******************** Transition hit ********************"/>
        <service-call name="ExampleServices.create#Person" in-map="context" out-map="context"/>
        <default-response url="."/>
    </transition>

    <actions>
    </actions>

    <widgets>
    <form-single name="createPerson" transition="createPerson" method="POST">
    <field name="firstName">
                <default-field>
                    <text-line size="30"/>
                </default-field>
            </field>
            <field name="lastName">
                <default-field>
                    <text-line size="30"/>
                </default-field>
            </field>
            <field name="emailAddress">
                <default-field>
                    <text-line size="30"/>
                </default-field>
            </field>
            <field name="submitButton">
                <default-field title="Submit">
                    <submit/>
                </default-field>
            </field>
            </form-single>
    </widgets>
</screen>
```

There is a lot going on in that file, so lets walk through it. 

* Starting off the file you will see the `<?xml version="1.0" encoding="UTF-8"?>`, this is called an encoding declaration in XML. There are some parsers that will not parse your XML if you do not include this tag, so it is always good to have it. It is also important to know that nothing can be before this tag, if there is something ahead of it by mistake the file will not render. 

* Inside the `<screen>` tag, the there is a `<transition>` tag that houses a `<service-call>` and a `<default-response>` tag. The `<transition>` tag can refer to transitioning between screens, or calling a service. In this example, we are doing the latter. The `<service-call>` tag is telling it what service to run, we will get into that more as we go along. The `<default-response>` tag says what screen to render after the transition is complete. In the example, it is ".", which means to stay on the current screen.

* The `actions` tags mean TODO.

* The `widgets` tags are where you put what you want to render on the screen. In this case, we are using it to render XML, but if you were rendering a HTML file the link to it would need to be here as well.

* The XML tags for the form are the `form-single`, `field`, `default-field`, and `text-line`.

* The `<log>` tag is how you would log something to show up in the terminal - it can be very useful with debugging and you'll see it used a few different times in this project for that very reason.

6. Now that we have our screens set up with our form, we need to add our service. Inside your `service` folder, create an XML file and add the following code:

    ``` 
    <services>
    <service verb="create" noun="Person" authenticate="anonymous-all">
        <in-parameters>
            <parameter name="firstName" required="true"/>
            <parameter name="middleName"/>
            <parameter name="lastName" required="true"/>
            <parameter name="emailAddress" required="true">
                <text-email message="Please enter a valid email"/>
            </parameter>
            </in-parameters>

        <out-parameters>
            <parameter name="partyId"/>
        </out-parameters>

        <actions>
            <log message="******************** TEST ********************"/>
            <log message="********************${context}********************"/>
            <service-call name="mantle.party.PartyServices.create#Person" in-map="context" out-map="context"/>
            <service-call name="mantle.party.ContactServices.store#PartyContactInfo" in-map="context" out- 
   map="context"/>
        </actions>
    </service>
   </services> 
    ```

As seen in the code above, all `<service>` tags in the file must be wrapped with `<services>` tags. A basic service tag must contain a verb attribute and should contain a noun attribute. The verb attribute is most often "create", "update", "store", "delete", or "find". The noun should be a valid entity name for entity auto-services. In other cases, the noun should describe what is being acted on. Together, the verb and noun create the name of the service that will be called in the screen's transition.

Every parameter being used by the service must be stated in the `<in-parameters>` tags. This is what the form is taking in and ultimately putting into the database. In this example, we are creating a person entity, so the form is taking in a first name, last name, and email. The `name` on the parameter must match both the name on the form field and that name for the value in Moqui.

`<out-parameters>` are what will be created, or sent out, when the service runs. Since we are creating a person, a partyId is going to be automatically generated for that person, so when we use the `<parameter name="partyId"/>` in the `<out-parameters>` we are saying that we want to capture that Id - we might need it for other services we are going to run to link other information to this person.

7. The next thing to do is add Groovy Services. Groovy is a programming language built on Java, and which is syntax-compatible with Java. This means that all valid Java code is also valid Groovy code. Moqui services may be written in Groovy. This involves creating a service in the service directory of a component, which calls the compiled Groovy code when invoked. Add a `build.gradle` file into the top level of your component directory - alongside your other folders and the `MonquiConf.xml` file, and add the following code: 

```
apply plugin: 'groovy'

sourceCompatibility = '1.8'

def jarBaseName = 'CompiledComponentName' // Customize compiled file name
def componentNode = parseComponent(project)
def moquiDir = file(projectDir.absolutePath + '/../../..')
def frameworkDir = file(moquiDir.absolutePath + '/framework')

version = componentNode.'@version'

repositories {
    flatDir name: 'localLib', dirs: frameworkDir.absolutePath + '/lib'
    jcenter()
}

tasks.withType(JavaCompile) { options.compilerArgs << "-proc:none" }
tasks.withType(GroovyCompile) { options.compilerArgs << "-proc:none" }

dependencies {
    compile project(':framework')
    testCompile project(':framework').configurations.testCompile.allDependencies
}

task cleanLib(type: Delete) { delete fileTree(dir: projectDir.absolutePath+'/lib', include: '*') }
clean.dependsOn cleanLib

jar {
    destinationDir = file(projectDir.absolutePath + '/lib') // Declaring compiled Groovy goes into lib directory
    baseName = jarBaseName
}
task copyDependencies { doLast {
    copy { from (configurations.runtime - project(':framework').configurations.runtime - project(':framework').jar.archivePath)
        into file(projectDir.absolutePath + '/lib') }
} }
copyDependencies.dependsOn cleanLib
jar.dependsOn copyDependencies
```

8. In addition to the `build.gradle` file, add a `component.xml` file into the top level of your component directory as well. Add the following code. Make sure to update the `name="DonationForm"` to match the name of your file. 

```
<?xml version="1.0" encoding="UTF-8"?>
<component xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://moqui.org/xsd/moqui-conf-2.1.xsd"
        name="DonationForm" version="1.3.0">
        <depends-on name="mantle-udm" version="2.0.0"/>
        <depends-on name="mantle-usl" version="2.0.0"/>
</component>
```

It is very important that you have the two `depends-on` tags - it will not work without these since they are what adds the service library and the data models. 

9. In your `data` folder, create a file called `seeds.xml` and add the following code. Make sure to to update all the file paths and places where the name of the component is used.

```
<?xml version="1.0" encoding="UTF-8"?>
<entity-facade-xml type="seed">
    <artifactGroups artifactGroupId="DonationFormApp">
        <artifacts artifactName="component://DonationForm/screen/GND-Donate/DonateForm*" artifactTypeEnumId="AT_XML_SCREEN_TRANS" inheritAuthz="Y" nameIsPattern="Y"/>
        <artifacts artifactName="component://DonationForm/screen/GND-Donate/DonateForm.xml" artifactTypeEnumId="AT_XML_SCREEN" inheritAuthz="Y" nameIsPattern="N"/>
        <artifacts artifactName="component://DonationForm/service/ExampleServices.xml" artifactTypeEnumId="AT_SERVICE" inheritAuthz="Y" nameIsPattern="N"/>
    </artifactGroups>
  <moqui.security.ArtifactAuthz 
    artifactAuthzId="DonationForm_AuthAll"
    userGroupId="ALL_USERS" 
    artifactGroupId="DonationFormApp"
    authzTypeEnumId="AUTHZT_ALWAYS"
    authzActionEnumId="AUTHZA_ALL" 
    />
</entity-facade-xml>
```

Here in the first section, we are basically saying what we want to have happen or allow with these files. For example, we are putting the `artifactTypeEnumId="AT_SERVICE"` attribute on the file we want to run our services. TODO: better way to explain this? 

In the second part of the file we are assigning our permissions for the component. Right now, these are setting all permissions to be wide open for anyone. 

All the names in this file are somewhat arbitrary - just make sure they are uniform on in the file. 

-  

Note: To view the app, go to localhost:8080/vapps/name-of-your-component-folder