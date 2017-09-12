### Requirements

**Platform version**

Office 365<br>
SharePoint 2013<br>
SharePoint 2016<br>

**Browsers**

BindTuning web parts should work in all modern browsers:

Firefox<br>
Chrome<br>
Safari<br>
Opera<br>
IE9+<br>

<br>
Localization is supported starting in the following web part versions:

**Alerts:** 2.5.1.14 <br>
**Calendar:** 2.5.1.15<br>
**Links:** 2.4.1.12<br>
**News:** 1.5.2.11<br>
**Slider:** 2.7.1.15<br>
**Tiles:** 3.5.1.14 <br>

BindTuning web parts include support for localization and although after installation you can only see 2 languages (EN and PT), this support can be extended to any language.


# How to start

## IF YOU DO NOT WANT TO INSTALL THE WEB PART


To add support for other languages to the web parts, please proceed as follows:

- Go to [BT - Web Parts](https://github.com/SofiaBind/bindlocalizationproject/tree/master/BT-Web%20Parts) and choose the web part that you want to translate.
- Open the respective web part folder and search for the **"webpartname" en-us.js** file;
- Open it and copy all the content.
- Then, create a new file inside the web part folder and rename it **"webpartname" "language". "version".js**. Inside this file, you can paste the content that you've copied before and start the strings translation. Start by changing the property lang from **en-us** to the **new language**.
-Once you translate all the strings to your new language use [this](https://jscompress.com/) (or another) web application to compress your file.
- Save it. If you are translating the **Tiles:** 3.5.1.14 JSON file, please save it as  **"Tiles" "newlanguage".3.5.1.14.js**

## IF YOU WANT TO INSTALL THE WEB PART

_Before starting SharePoint Designer is required in order to accomplish the steps described in this article. If you need to download it please follow this [link](https://www.microsoft.com/en-us/download/details.aspx?id=35491)._

Please go to [bindtuning.com](bindtuning.com/webparts) and click **Start your free trial** and follow the instructions.
[Here](https://support.bind.pt/hc/en-us/articles/212173366-Install-a-WSP-web-part-sandbox-) you'll find a tutorial to help you in the installation process.

After that, you can find the **Web part Documentation** link in the readme.md file, inside the web part folder, here: [BT - Web Parts](https://github.com/SofiaBind/bindlocalizationproject/tree/master/BT-Web%20Parts). After reading it, you'll be able to work with the web part.<br>
<br> 
<br>

Let's start the localization process!

- **Open the site** where you have your web part installed using **SharePoint Designer**
- Go to _All Files > Style Library > BT WebParts Add-ins > web part name > language_
- Check out and edit the file **languages.js**
- **Append** to the existent structure the **country code** and the name of the language (in this example we are adding Spanish to the list) <br>

  **e.g.**<br>
          window.BT.v2sliderWP.lang.files = {<br>
	  "en-us": "English (US)",<br>
	  "pt-pt": "Português (PT)",<br>
	  "es-es": "Spanish (ES)"<br>
  }<br>

- **Save** the file, **check-in** and **publish** the major version. The new language option will appear in the **web part settings** under the **Advanced Options group** 
![](https://github.com/SofiaBind/bindlocalizationproject/blob/master/Assests/language.png?raw=true)
<br>

- Copy the original file **en-us.js** and **rename it** to the country code added in the languages.js <br> **e.g.** es-es.js
- **Check-out** and **edit** the renamed file
- For performance reasons, the file is compressed. Copy all the content to the file and use [this](http://jsbeautifier.org/) (or another) web application  to **uncompress** the file
- **Paste the uncompressed** code in the file
- This file contains a JSON object with all the strings used by the web part. Start by **changing the property lang** from en-us to the new language.<br> 
  **e.g:** window.BT.v2sliderWP.lang["es-es"]
- Once you **translate all the strings** to your new language use [this](https://jscompress.com/)  (or another) web application to **compress** your file.
- **Check-in** and **publish** the major version
- Edit your **web part settings** and **select the desired language** to be displayed
- The web part is translated to the new language!





# Troubleshooting

### **Non-translated strings**

When a new web part version is published, new text and labels may be added, which are not yet translated in your translation file.

You will identify non-translated strings in the format **##TEXT##**. 

The following example shows a non-translated string in the web part settings title, in the format:<br>
 **##[WEBPART_NEW_ITEM][SLIDE_SETTINGS_HEADING]##**

![](https://raw.githubusercontent.com/SofiaBind/bindlocalizationproject/486e6f093e516b9a4b2e3c5be506211862b1afa6/Assests/Pasted%20image%20at%202017_09_08%2011_57%20AM.png)


The **WEBPART_NEW_ITEM** represents the object where the string is missing and the **SLIDE_SETTINGS_HEADING** represents the missing property.

To add the missing string to the web part, please proceed as follows:

- **Open the site** using SharePoint Designer
- Go to _All Files > Style Library > BT WebParts Add-ins > web part name > language_
- **Check-out** and **edit** the .js file with the country code you are using
- For performance reasons the file is compressed. **Copy** all the content to the file and use [this](http://jsbeautifier.org/) (or another) web application to **uncompress** the file.
- In the .js file, locate the non-translated object, by searching for its object name. In this example it would be **WEBPART_NEW_ITEM**
- **Add** the new property and its **translation**<br>
**e.g:**<br>
webpart_new_item: {<br>
        ...<br>
          modal_heading: "Crear nueva diapositiva",<br>
          edit_heading: "Editar diapositiva"<br>
          slide_settings_heading: "Configuración de diapositivas"<br>
    }<br>
- Once you **translate all the non-translated strings**, use [this](https://jscompress.com/) (or another) web application to compress your file.
- **Check-in** and **publish** the major version.

After all this process, please paste the translation content in a .JSON file, use [this](https://jscompress.com/) (or another) web application to compress your file and upload it to its respective folder, [here](https://github.com/SofiaBind/bindlocalizationproject/tree/master/BT-Web%20Parts) in **BindTuning Localization Project**- - If you are translating the **Tiles:** 3.5.1.14 JSON file, please save it as  **"Tiles" "newlanguage".3.5.1.14.js**





