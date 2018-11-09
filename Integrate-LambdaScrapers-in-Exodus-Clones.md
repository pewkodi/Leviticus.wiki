1. Modifiy the addon.xml for the plugin.video.useraddon
     - Add the code `<import addon="script.module.lambdascrapers" />` between the requires tags
2. Add the lambdascrapers category to the settings.xml in the plugin.video.addon resources folder
    `<category label="External Scrapers">
        <setting label="LambdaScrapers Settings" type="action" option="close" action="RunPlugin(plugin://script.module.lambdascrapers/?mode=LambdaSettings)"/>
    </category>
</settings>`
at the end of the file.

3. Edit the sources.py file. This is usually in the addons folder under scrips.module.addon then /lib/resources/lib/modules/ look for sources.py and edit.

    add the code at around line 34:

    `try: import lambdascrapers`

    `except: pass`

    add code at line 329:

    `#try: sourceDict = [(i[0], i[1], control.setting('provider.' + i[0])) for i in sourceDict]`

    `try: sourceDict = [(i[0], i[1], control.addon("script.module.lambdascrapers").getSetting('provider.' + i[0])) for   i  in sourceDict]`

    add code at line 1163:

    `try: from lambdascrapers import sources`

    `except: pass`

     The links for examples are here:
[addon.xml](https://github.com/pewkodi/plugin.video.leviticus/blob/master/addon.xml)
[settings.xml](https://github.com/pewkodi/plugin.video.leviticus/blob/master/resources/settings.xml)
[sources.py](https://github.com/pewkodi/script.module.leviticus/blob/master/lib/resources/lib/modules/sources.py)

4. Once the lambdascrapers is added. You can activate by opening settings of your addon and going to the external scrapers category tab[it will be on the top scroll to the right] then choose lambdascrapers -> have the module set to Lambdascrapers then enable all providers. 

