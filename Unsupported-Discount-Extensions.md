Most [Discount extensions](http://www.pell.portland.or.us/~orc/Code/discount/#Url.callback.functions) are supported by RDiscount. Here are the ones that aren't and the reason why.

<table>
  <tr>
    <th>Flag</th>
    <th>Official Documentation</th>
    <th>Reason Unsupported</th>
  </tr>
  <tr>
    <td>MKD_TAGTEXT</td>
    <td>Process text inside an html tag; no &lt;em&gt;, no &lt;bold&gt;, no html or [] expansion</td>
    <td><a href="https://github.com/Orc/discount/issues/75">Unclear official documentation.</a></td>
  </tr>
  <tr>
    <td>MKD_CDATA</td>
    <td>Generate code for xml <tt>![CDATA[...]]</tt></td>
    <td>I'm not convinced this is useful.<br/>File an issue if you disagree.</td>
  </tr>
  <tr>
    <td>MKD_NORELAXED</td>
    <td>Emphasis happens <i>everywhere</i></td>
    <td>Unclear official documentation.</td>
  </tr>
  <tr>
    <td>MKD_1_COMPAT</td>
    <td>Compatability with MarkdownTest_1.0</td>
    <td>I'm not convinced this is useful.<br/>File an issue if you disagree.</td>
  </tr>
  <tr>
    <td>MKD_NODIVQUOTE</td>
    <td>Forbid <tt>&gt;%class%</tt> blocks</td>
    <td>Unclear official documentation.</td>
  </tr>
  <tr>
    <td>MKD_NOALPHALIST</td>
    <td>Forbid alphabetic lists</td>
    <td>I'm not convinced this is useful.<br/>File an issue if you disagree.</td>
  </tr>
  <tr>
    <td>MKD_NODLIST</td>
    <td>Forbid definition lists</td>
    <td>I'm not convinced this is useful.<br/>File an issue if you disagree.</td>
  </tr>
  <tr>
    <td>MKD_NOSTYLE</td>
    <td><i>n/a</i></td>
    <td><a href="https://github.com/Orc/discount/issues/74">Not officially documented.</a></td>
  </tr>
</table>
