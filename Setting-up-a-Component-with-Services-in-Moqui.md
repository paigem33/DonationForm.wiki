# Setting up a Component with Services in Moqui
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

2. Inside the `screen` folder, create an XML file - we named ours `GND-Donate.xml`, but it might be helpful to name it the same as the component itself - and another folder. The XML file and this folder must share the same name. Inside that folder you just created, add another XML file - we named ours `DonateForm.xml`. TODO: add image with example and explanation about screens/subscreens.

3. In the XML file you just created, add the following code. Be sure you change `default-item="DonateForm"` to whatever you named your file. 

    `<?xml version="1.0" encoding="UTF-8"?>`
`<screen require-authentication="false" standalone="true"`
    `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://moqui.org/xsd/xml-screen-2.1.xsd">`
    `<subscreens default-item="DonateForm" />`
    `<widgets>`
        `<subscreens-active/>`
    `</widgets>`
`</screen> `

4. Inside your MoquiConf.xml file, add the following code. Make sure you update the `location="component://DonationForm/screen/GND-Donate.xml"` and `name="DonationForm"` to match your files.

    `<?xml version="1.0" encoding="UTF-8" ?>`
`<!-- No copyright or license for configuration file, details here are not considered a creative work. -->`
`<moqui-conf`
    `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://moqui.org/xsd/moqui-conf-2.1.xsd">`
    `<screen-facade>`
        `<screen location="component://webroot/screen/webroot/apps.xml">`
            `<subscreens-item name="DonationForm" menu-title="Donate" menu-index="2" location="component://DonationForm/screen/GND-Donate.xml" menu-include="Y"/> `
        `</screen>`
    `</screen-facade>`
`</moqui-conf>`

5. Inside the file for your subscreen, in our case `DonateForm.xml`, add the following code. 
    TODO: fix weird spacing on code blocks

    `<?xml version="1.0" encoding="UTF-8"?>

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
</screen>`

6. There is a lot going on in that file, so lets walk through it. 

    * The first set of tags inside the `screen` tag is the `transition` and associated tags. That the `transition` tags mean and do is TODO. Within in them are the `service-call` and that does TODO. The `Default-response` tag is pretty simple, it means TODO.

    * The `actions` tags mean TODO.

    * The `widgets` tags mean TODO. 

    * The XML tags for the form are the `form-single`, `field`, `default-field`, and `text-line`.


