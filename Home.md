# LangManager Wiki
LangManager is a jQuery plugin that helps you translate all your web pages in any language you want to.
To start working with LangManager you need to import it and it's dipendencies.
Now you have to call it's constructor, here's an example

<code>var langMgr = new langManager({
              'pattern': './',
              'defLang': 'italian',
              'defTranslate': true
            });
</code>
<table class="tg">
  <tr>
    <th class="tg-yw4l"><b>Parameter</b></th>
    <th class="tg-yw4l"><b>Values</b></th>
    <th class="tg-yw4l"><b>Type</b></th>
  </tr>
  <tr>
    <td class="tg-yw4l">pattern</td>
    <td class="tg-yw4l">where your json files are</td>
    <td class="tg-yw4l">string</td>
  </tr>
  <tr>
    <td class="tg-yw4l">defLang</td>
    <td class="tg-yw4l">default language</td>
    <td class="tg-yw4l">string</td>
  </tr>
  <tr>
    <td class="tg-yw4l">defTranslate</td>
    <td class="tg-yw4l">if it should translate the text by default</td>
    <td class="tg-yw4l">boolean</td>
  </tr>
</table>

Now to actually get your text on the page you just need to add a 'content' attribute to your element with as a value the key specified in the JSON file.
It is also possible to use html elements inside the json file that will be rendered on the page.