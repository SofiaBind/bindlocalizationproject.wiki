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

To add support for other languages to the web parts, please proceed as follows:

- Go to [BT - Web Parts](https://github.com/SofiaBind/bindlocalizationproject/tree/master/BT-Web%20Parts) and choose the web part that you want to translate.
- Open the respective web part folder and search for the **"webpartname" en-us.js** file;
- Open it and copy all the content.
- Then, create a new file inside the web part folder and rename it **"webpartname" "language".js**. Inside this file, you can paste the content that you've copied before and start the strings translation. Start by changing the property lang from **en-us** to the **new language**.
-Once you translate all the strings to your new language use [this](https://jscompress.com/) (or another) web application to compress your file.
- Save it. If you are translating the **Tiles:** 3.5.1.14 JSON file, please save it as  **"Tiles" "newlanguage".3.5.1.14.js**


# Troubleshooting

The following example shows a non-translated string in the web part settings title, in the format:<br>
 **##[WEBPART_NEW_ITEM][SLIDE_SETTINGS_HEADING]##**

![](https://raw.githubusercontent.com/SofiaBind/bindlocalizationproject/486e6f093e516b9a4b2e3c5be506211862b1afa6/Assests/Pasted%20image%20at%202017_09_08%2011_57%20AM.png)


The **WEBPART_NEW_ITEM** represents the object where the string is missing and the **SLIDE_SETTINGS_HEADING** represents the missing property.


# New versions, new strings

Every time we release a new web part version, there is a chance of having non-translated new strings.