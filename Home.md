Welcome to the Notes wiki!

You can save your notes in this program and export/import them in the JSON format.

You can also save here formatted source code (now is implemented support for C#, see instruction below).

### Save formatted C# source code:

1. (Optional – if you need arrange indents in your C# source code.) On the https://codebeautify.org/csharpviewer replace the next function (paste next function code in the browser Developer Tools):
<pre style='color:#000020;background:#f6f8ff;'>
function FormatJS() {
  editorResult.getSession().setUseWrapMode(!1);
  var e = editorAce.getValue();
  if (0 < e.trim().length) {
    var t = js_beautify(e, {
      indent_size: 4,         // &lt;- Changed here. The default indent is 1, I consider this is not so beauty. :)
      indent_char: ' ',
      "brace_style": "expand"
    });
    'actionscript' == viewname ? setOutputMsg('Beautify Action Script') :
    'csharpviewer' == viewname ? (setOutputMsg('Beautify C#'), t = (t = t.split('= >').join('=>')).split('> =').join('>=')) :
    'javaviewer' == viewname ? (setOutputMsg('Beautify Java'), t = t.split('- >').join('->')) :
    'jsviewer' == viewname && (setOutputMsg('Beautify Javascript'), $('#resultDiv1').hide()),
    editorResult.setValue(t)
  }
}
</pre>
Beautify your C# code. (It uses https://github.com/beautify-web/js-beautify.)

2. Paste your code to the http://csharpindepth.com/CodeFormatterTool.aspx or https://tohtml.com/ as you prefer and format it.

3. Save the result html to your notes.