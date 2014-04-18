  <p class="resume"><span xml:lang="en" lang="en">This documentation concerns the W3C schema that validates the OpenEdition TEI model. This validation notably includes the automatic encoding of bibliographic references produced by the Bilbo system.</span></p>
  <p class="resume"><span xml:lang="en" lang="en"><span xml:lang="en" lang="en">It complements the guidelines </span><a href="http://www.lodel.org/719"><span xml:lang="en" lang="en">Creating a TEI document with Lodel 1.0</span></a><span xml:lang="en" lang="en">.</span></span></p>
  <p class="resume"><span xml:lang="en" lang="en">The W3C schema is available online at this address: <a href="http://www.lodel.org/ns/">http://www.lodel.org/ns/</a>.</span></p>

<div id="toc" class="section">
<h2 class="section hidden"><span class="text">Plan</span></h2>
<div class="tocSection1"><a href="#tocto1n1" id="tocfrom1n1">Note about this documentation</a></div>
<div class="tocSection1"><a href="#tocto1n2" id="tocfrom1n2">To validate an XML document with the W3C schema</a></div>
<div class="tocSection1"><a href="#tocto1n3" id="tocfrom1n3">Description of the content of the elements</a></div>
<div class="tocSection3"><a href="#tocto3n1" id="tocfrom3n1">ab</a></div>
<div class="tocSection3"><a href="#tocto3n2" id="tocfrom3n2">abbr</a></div>
<div class="tocSection3"><a href="#tocto3n3" id="tocfrom3n3">affiliation</a></div>
<div class="tocSection3"><a href="#tocto3n4" id="tocfrom3n4">anchor</a></div>
<div class="tocSection3"><a href="#tocto3n5" id="tocfrom3n5">appInfo</a></div>
<div class="tocSection3"><a href="#tocto3n6" id="tocfrom3n6">application</a></div>
<div class="tocSection3"><a href="#tocto3n7" id="tocfrom3n7">author</a></div>
<div class="tocSection3"><a href="#tocto3n8" id="tocfrom3n8">availability</a></div>
<div class="tocSection3"><a href="#tocto3n9" id="tocfrom3n9">back</a></div>
<div class="tocSection3"><a href="#tocto3n10" id="tocfrom3n10">bibl</a></div>
<div class="tocSection3"><a href="#tocto3n11" id="tocfrom3n11">biblFull</a></div>
<div class="tocSection3"><a href="#tocto3n12" id="tocfrom3n12">biblScope</a></div>
<div class="tocSection3"><a href="#tocto3n13" id="tocfrom3n13">body</a></div>
<div class="tocSection3"><a href="#tocto3n14" id="tocfrom3n14">cell</a></div>
<div class="tocSection3"><a href="#tocto3n15" id="tocfrom3n15">code</a></div>
<div class="tocSection3"><a href="#tocto3n16" id="tocfrom3n16">date</a></div>
<div class="tocSection3"><a href="#tocto3n17" id="tocfrom3n17">desc</a></div>
<div class="tocSection3"><a href="#tocto3n18" id="tocfrom3n18">div</a></div>
<div class="tocSection3"><a href="#tocto3n19" id="tocfrom3n19">edition</a></div>
<div class="tocSection3"><a href="#tocto3n20" id="tocfrom3n20">editor</a></div>
<div class="tocSection3"><a href="#tocto3n21" id="tocfrom3n21">email</a></div>
<div class="tocSection3"><a href="#tocto3n22" id="tocfrom3n22">encodingDesc</a></div>
<div class="tocSection3"><a href="#tocto3n23" id="tocfrom3n23">extent</a></div>
<div class="tocSection3"><a href="#tocto3n24" id="tocfrom3n24">figure</a></div>
<div class="tocSection3"><a href="#tocto3n25" id="tocfrom3n25">fileDesc</a></div>
<div class="tocSection3"><a href="#tocto3n26" id="tocfrom3n26">forename</a></div>
<div class="tocSection3"><a href="#tocto3n27" id="tocfrom3n27">front</a></div>
<div class="tocSection3"><a href="#tocto3n28" id="tocfrom3n28">graphic</a></div>
<div class="tocSection3"><a href="#tocto3n29" id="tocfrom3n29">head</a></div>
<div class="tocSection3"><a href="#tocto3n30" id="tocfrom3n30">hi</a></div>
<div class="tocSection3"><a href="#tocto3n31" id="tocfrom3n31">idno</a></div>
<div class="tocSection3"><a href="#tocto3n32" id="tocfrom3n32">item</a></div>
<div class="tocSection3"><a href="#tocto3n33" id="tocfrom3n33">keywords</a></div>
<div class="tocSection3"><a href="#tocto3n34" id="tocfrom3n34">label</a></div>
<div class="tocSection3"><a href="#tocto3n35" id="tocfrom3n35">language</a></div>
<div class="tocSection3"><a href="#tocto3n36" id="tocfrom3n36">langUsage</a></div>
<div class="tocSection3"><a href="#tocto3n37" id="tocfrom3n37">lb</a></div>
<div class="tocSection3"><a href="#tocto3n38" id="tocfrom3n38">link</a></div>
<div class="tocSection3"><a href="#tocto3n39" id="tocfrom3n39">list</a></div>
<div class="tocSection3"><a href="#tocto3n40" id="tocfrom3n40">listBibl</a></div>
<div class="tocSection3"><a href="#tocto3n41" id="tocfrom3n41">meeting</a></div>
<div class="tocSection3"><a href="#tocto3n42" id="tocfrom3n42">name</a></div>
<div class="tocSection3"><a href="#tocto3n43" id="tocfrom3n43">nameLink</a></div>
<div class="tocSection3"><a href="#tocto3n44" id="tocfrom3n44">note</a></div>
<div class="tocSection3"><a href="#tocto3n45" id="tocfrom3n45">notesStmt</a></div>
<div class="tocSection3"><a href="#tocto3n46" id="tocfrom3n46">orgName</a></div>
<div class="tocSection3"><a href="#tocto3n47" id="tocfrom3n47">p</a></div>
<div class="tocSection3"><a href="#tocto3n48" id="tocfrom3n48">pb</a></div>
<div class="tocSection3"><a href="#tocto3n49" id="tocfrom3n49">persName</a></div>
<div class="tocSection3"><a href="#tocto3n50" id="tocfrom3n50">profileDesc</a></div>
<div class="tocSection3"><a href="#tocto3n51" id="tocfrom3n51">projectDesc</a></div>
<div class="tocSection3"><a href="#tocto3n52" id="tocfrom3n52">ptr</a></div>
<div class="tocSection3"><a href="#tocto3n53" id="tocfrom3n53">publicationStmt</a></div>
<div class="tocSection3"><a href="#tocto3n54" id="tocfrom3n54">publisher</a></div>
<div class="tocSection3"><a href="#tocto3n55" id="tocfrom3n55">pubPlace</a></div>
<div class="tocSection3"><a href="#tocto3n56" id="tocfrom3n56">q</a></div>
<div class="tocSection3"><a href="#tocto3n57" id="tocfrom3n57">quote</a></div>
<div class="tocSection3"><a href="#tocto3n58" id="tocfrom3n58">ref</a></div>
<div class="tocSection3"><a href="#tocto3n59" id="tocfrom3n59">relatedItem</a></div>
<div class="tocSection3"><a href="#tocto3n60" id="tocfrom3n60">rendition</a></div>
<div class="tocSection3"><a href="#tocto3n61" id="tocfrom3n61">resp</a></div>
<div class="tocSection3"><a href="#tocto3n62" id="tocfrom3n62">respStmt</a></div>
<div class="tocSection3"><a href="#tocto3n63" id="tocfrom3n63">roleName</a></div>
<div class="tocSection3"><a href="#tocto3n64" id="tocfrom3n64">row</a></div>
<div class="tocSection3"><a href="#tocto3n65" id="tocfrom3n65">s</a></div>
<div class="tocSection3"><a href="#tocto3n66" id="tocfrom3n66">sourceDesc</a></div>
<div class="tocSection3"><a href="#tocto3n67" id="tocfrom3n67">surname</a></div>
<div class="tocSection3"><a href="#tocto3n68" id="tocfrom3n68">table</a></div>
<div class="tocSection3"><a href="#tocto3n69" id="tocfrom3n69">tagsDecl</a></div>
<div class="tocSection3"><a href="#tocto3n70" id="tocfrom3n70">TEI</a></div>
<div class="tocSection3"><a href="#tocto3n71" id="tocfrom3n71">teiHeader</a></div>
<div class="tocSection3"><a href="#tocto3n72" id="tocfrom3n72">text</a></div>
<div class="tocSection3"><a href="#tocto3n73" id="tocfrom3n73">textClass</a></div>
<div class="tocSection3"><a href="#tocto3n74" id="tocfrom3n74">title</a></div>
<div class="tocSection3"><a href="#tocto3n75" id="tocfrom3n75">titleStmt</a></div>
<div class="tocSection1"><a href="#tocto1n4" id="tocfrom1n4">List of elements specific to Bilbo</a></div>
<div class="tocSection1"><a href="#tocto1n5" id="tocfrom1n5">List of elements shared with Bilbo</a></div>
</div>

<div class="text wResizable ">
  <h1 class="texte"><a href="#tocfrom1n1" id="tocto1n1">Note about this documentation</a></h1>
  <p class="texte"><span xml:lang="en">The overall definition of each element and attribute is given by the TEI guidelines.</span></p>
  <ul class="texte">
    <li>
      <p class="texte"><span xml:lang="en">For elements: <a href="http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/REF-ELEMENTS.html">http://www.tei-c.org/​release/​doc/​tei-p5-doc/​fr/​html/​REF-ELEMENTS.html</a></span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">For attributes: <a href="http://www.tei-c.org/release/doc/tei-p5-doc/fr/html/REF-ATTS.html">http://www.tei-c.org/​release/​doc/​tei-p5-doc/​fr/​html/​REF-ATTS.html</a></span></p>
    </li>
  </ul>
  <p class="texte"><span xml:lang="en">The specific use of the OpenEdition TEI elements is commented in the guidelines “Creating a TEI document with Lodel 1.0”.</span></p>
  <p class="texte"><span xml:lang="en">When no further indication is provided, attributes are optional and their values match those of the TEI guidelines by default.</span></p>
  <h1 class="texte"><a href="#tocfrom1n2" id="tocto1n2">To validate an XML document with the W3C schema</a></h1>
  <p class="texte"><span xml:lang="en">To validate an XML TEI document with the OpenEdition TEI schema:</span></p>
  <ul class="texte">
    <li>
      <p class="texte"><span xml:lang="en">If necessary, delete the DOCTYPE tag on top of the document that must be validated.</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">In the TEI root tag, add these two attributes:</span></p>
    </li>
  </ul>
  <p class="code"><span xml:lang="en">xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.tei-c.org/ns/1.0 http://www.lodel.org/​ns/​tei.openedition.1.0.xsd"</span></p>
  <h1 class="texte"><a href="#tocfrom1n3" id="tocto1n3">Description of the content of the elements</a></h1>
  <h3 class="texte"><a href="#tocfrom3n1" id="tocto3n1">ab</a></h3>
  <p class="texte"><strong>Attributes:</strong> @rend @rendition @subtype @type @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>desc label application availability encodingDesc projectDesc publicationStmt sourceDesc body div front</p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: s </span>hi lb note pb ptr ref figure anchor</p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | figure | ref | ptr)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n2" id="tocto3n2">abbr</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: hi</span></p>
  <p class="code">(#PCDATA | hi)*</p>
  <h3 class="texte"><a href="#tocfrom3n3" id="tocto3n3">affiliation</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author editor</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s email hi lb note pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | lb | pb | anchor | note | email)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n4" id="tocto3n4">anchor</a></h3>
  <p class="texte"><strong>Attributes</strong>: @corresp @subtype @type @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>s author bibl date desc editor email head hi item label listBibl name note p q ref title cell ab seg affiliation forename orgName persName roleName surname back body div front</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: empty element</span></p>
  <p class="code"><span xml:lang="en">EMPTY</span></p>
  <h3 class="texte"><a href="#tocfrom3n5" id="tocto3n5">appInfo</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: encodingDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: application</span></p>
  <p class="code"><span xml:lang="en">(application)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n6" id="tocto3n6">application</a></h3>
  <p class="texte"><strong>Attributes</strong>: @ident @version @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: appInfo</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: desc label p ptr ref ab</span></p>
  <p class="code"><span xml:lang="en">((desc | label)+, ((ref | ptr)* | (p | ab)*))</span></p>
  <h3 class="texte"><a href="#tocfrom3n7" id="tocto3n7">author</a></h3>
  <p class="texte"><strong>Attributes:</strong> @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: bibl note </span>titleStmt</p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>s email hi lb name note pb ptr ref anchor affiliation forename orgName persName roleName surname</p>
  <p class="code"><span xml:lang="en">(#PCDATA | s | hi | lb | pb | ref | ptr | anchor | note | email | affiliation | surname | forename | orgName | roleName | name | persName)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n8" id="tocto3n8">availability</a></h3>
  <p class="texte"><strong>Attributes:</strong> @status @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@status</em>: optionnal, closed list of values: free, unknown, restricted</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: publicationStmt</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: p ab</span></p>
  <p class="code"><span xml:lang="en">(p | ab)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n9" id="tocto3n9">back</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: text</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: lb pb anchor div</span></p>
  <p class="code">(div | pb | lb | anchor)*</p>
  <h3 class="texte"><a href="#tocfrom3n10" id="tocto3n10">bibl</a></h3>
  <p class="texte"><strong>Attributes</strong>: @type @subtype @rend @rendition @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>listBibl note p quote relatedItem seg</p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>s abbr author biblScope date editor hi lb meeting note pb ptr pubPlace publisher ref relatedItem title edition extent anchor</p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | ref | ptr | author | editor | meeting | edition | title | abbr | pubPlace | publisher | date | biblScope | relatedItem | extent)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n11" id="tocto3n11">biblFull</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: sourceDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: noteStmt publicationStmt titleStmt</span></p>
  <p class="code"><span xml:lang="en">(titleStmt, publicationStmt, notesStmt?)</span></p>
  <h3 class="texte"><a href="#tocfrom3n12" id="tocto3n12">biblScope</a></h3>
  <p class="texte"><strong>Attributes</strong>: @type @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@unit:</em> optionnal, open list of values: vol, issue, pp, ll, chap, part</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: hi</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n13" id="tocto3n13">body</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: text</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain:</span></strong><span xml:lang="en"> </span>head lb list note p pb ptr q quote ref figure table ab anchor div</p>
  <p class="code"><span xml:lang="en">((pb | lb | anchor | note | figure | p | ab | list | table | q | quote | ref | ptr)*, (head, (pb | lb | anchor | note | figure | p | ab | list | table | q | quote | ref | ptr )*)?, (div, (pb | lb | anchor)*)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n14" id="tocto3n14">cell</a></h3>
  <p class="texte"><strong>Attributes</strong>: @cols @rend @rendition @rows @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: row</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb ptr ref table anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | ref | ptr | table)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n15" id="tocto3n15">code</a></h3>
  <p class="texte"><strong>Attributes</strong>: @lang @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: p</span></p>
  <p class="texte"><strong>May contain</strong>: données textuelles uniquement</p>
  <p class="code">(#PCDATA)</p>
  <h3 class="texte"><a href="#tocfrom3n16" id="tocto3n16">date</a></h3>
  <p class="texte"><strong>Attributes</strong>: @when @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@when</em>: optionnal, may be empty</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl meeting note edition publicationStmt</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | lb | pb | anchor | note)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n17" id="tocto3n17">desc</a></h3>
  <p class="texte"><strong><span xml:lang="en">Attributes</span></strong><span xml:lang="en">: @xml:id </span>@xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: application</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: lb p pb ptr ref ab anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | p | ab | pb | lb | anchor | ref | ptr)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n18" id="tocto3n18">div</a></h3>
  <p class="texte"><strong>Attributes</strong>: @subtype @type @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: back body div front</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>head lb list listBibl note p pb ptr q quote ref figure table ab anchor div</p>
  <p class="code"><span xml:lang="en">(((pb | lb | anchor | note | figure | p | ab | table | q | quote | ref | ptr)*, (head, (pb | lb | anchor | note | figure | p | ab | list | table | q | quote | ref | ptr)*)?, (div, (lb | pb | anchor)*)*) | listBibl)</span></p>
  <h3 class="texte"><a href="#tocfrom3n19" id="tocto3n19">edition</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: date hi</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | date)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n20" id="tocto3n20">editor</a></h3>
  <p class="texte"><strong>Attributes</strong>: @role @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@role:</em> optionnal, closed list of values: translator, excavationsdirector</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note titleStmt</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s email hi lb name note pb anchor affiliation forename orgName persName roleName surname ref ptr</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | s | hi | lb | pb | ref | ptr | anchor | note | email | affiliation | surname | forename | orgName | roleName | name | persName)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n21" id="tocto3n21">email</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: author editor </span>affiliation orgName roleName</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | lb | pb | anchor | note)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n22" id="tocto3n22">encodingDesc</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: teiHeader</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: p appInfo ProjectDesc tagsDecl ab</span></p>
  <p class="code"><span xml:lang="en">(projectDesc | tagsDecl | appInfo | p | ab)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n23" id="tocto3n23">extent</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: hi</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n24" id="tocto3n24">figure</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>p q ab seg body div</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: graphic</span></p>
  <p class="code"><span xml:lang="en">(graphic)</span></p>
  <h3 class="texte"><a href="#tocfrom3n25" id="tocto3n25">fileDesc</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: teiHeader</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: publicationStmt sourceDesc titleStmt</span></p>
  <p class="code"><span xml:lang="en">(titleStmt, publicationStmt, sourceDesc+)</span></p>
  <h3 class="texte"><a href="#tocfrom3n26" id="tocto3n26">forename</a></h3>
  <p class="texte"><strong>Attributes</strong>: @full @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@full:</em> optionnal, closed list of values: yes, abb, init</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author editor persName</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | lb | pb | anchor | note)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n27" id="tocto3n27">front</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: text</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: lb note p pb ab anchor div</span></p>
  <p class="code"><span xml:lang="en">(div | pb | lb | anchor | note | p | ab)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n28" id="tocto3n28">graphic</a></h3>
  <p class="texte"><strong>Attributes</strong>: @url @xml:id @xml:lang</p>
  <p class="texte"><em>@url:</em> required</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: figure</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: empty element</span></p>
  <p class="code"><span xml:lang="en">EMPTY</span></p>
  <h3 class="texte"><a href="#tocfrom3n29" id="tocto3n29">head</a></h3>
  <p class="texte"><strong>Attributes</strong>: @subtype @type @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>listBibl <span xml:lang="en">body div</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb ptr ref anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | ref | ptr)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n30" id="tocto3n30">hi</a></h3>
  <p class="texte"><strong>Attributes</strong>: @rend @rendition @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: s </span>abbr author bibl biblScope date editor email head hi item meeting name note p pubPlace publisher q ref title cell edition extent ab seg affiliation forename orgName persName roleName surname</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb ptr ref anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | ref | ptr)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n31" id="tocto3n31">idno</a></h3>
  <p class="texte"><strong>Attributes</strong>: @type @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: publicationStmt</span></p>
  <p class="texte"><strong>May contain</strong>: données textuelles uniquement</p>
  <p class="code">(#PCDATA)</p>
  <h3 class="texte"><a href="#tocfrom3n32" id="tocto3n32">item</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: list</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb list note p pb ptr ref anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | ref | ptr | p | list)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n33" id="tocto3n33">keywords</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @scheme @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: textClass</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: list</span></p>
  <p class="code"><span xml:lang="en">(list)</span></p>
  <h3 class="texte"><a href="#tocfrom3n34" id="tocto3n34">label</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: application</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: lb p pb ab anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | p | ab | pb | lb | anchor)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n35" id="tocto3n35">language</a></h3>
  <p class="texte"><strong>Attributes</strong>: @ident @xml:id @xml:lang</p>
  <p class="texte"><em>@ident:</em> required</p>
  <p class="texte"><strong>Contained by</strong>: langUsage</p>
  <p class="texte"><strong>May contain</strong>: données textuelles uniquement</p>
  <p class="code"><span xml:lang="en">(#PCDATA)</span></p>
  <h3 class="texte"><a href="#tocfrom3n36" id="tocto3n36">langUsage</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: profileDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: language</span></p>
  <p class="code"><span xml:lang="en">(langage)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n37" id="tocto3n37">lb</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>s author bibl date desc editor email head hi item label listBibl name note p q quote ref title cell ab seg affiliation forename orgName persName roleName surname back body div front</p>
  <p class="texte"><strong>May contain</strong>: empty element</p>
  <p class="code">EMPTY</p>
  <h3 class="texte"><a href="#tocfrom3n38" id="tocto3n38">link</a></h3>
  <p class="texte"><strong>Attributes</strong>: @target @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@target:</em> required</span></p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>bibl</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: empty element</span></p>
  <p class="code"><span xml:lang="en">EMPTY</span></p>
  <h3 class="texte"><a href="#tocfrom3n39" id="tocto3n39">list</a></h3>
  <p class="texte"><strong>Attributes</strong>: @type @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@type</em>: optionnal, closed list of values: ordered, unordered</span></p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>item note keywords body div</p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: item </span>lb pb anchor</p>
  <p class="code"><span xml:lang="en">(lb | pb | anchor)*, (item, (lb | pb | anchor)*)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n40" id="tocto3n40">listBibl</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>listBibl<span xml:lang="en"> div</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>bibl head lb listBibl pb anchor</p>
  <p class="code"><span xml:lang="en">(lb | pb | anchor)*, (((bibl, (lb | pb | anchor)*)+, (listBibl, (lb | pb | anchor)*)*) | (head, (lb | pb | anchor | bibl)*, (listBibl, (lb | pb | anchor)*)*))</span></p>
  <h3 class="texte"><a href="#tocfrom3n41" id="tocto3n41">meeting</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: date hi</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | date)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n42" id="tocto3n42">name</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @full @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><em>@full:</em> optionnal, closed list of values: yes, abb, init</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author editor respStmt</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | lb | pb | anchor | note)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n43" id="tocto3n43">nameLink</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>hi lb pb anchor</p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | pb | lb | anchor)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n44" id="tocto3n44">note</a></h3>
  <p class="texte"><strong>Attributes</strong>: @n @place @resp @type @subtype @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@place:</em> optionnal, closed list of values: foot, end</span></p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>s author bibl editor email head hi item name note p q ref title cell notesStmt ab seg affiliation forename orgName persName roleName surname body div front</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s abbr author bibl biblScope date editor hi lb list meeting note p pb ptr pubPlace publisher ref relatedItem title edition extent anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | ref | ptr | author | editor | meeting | edition | title | abbr | pubPlace | publisher | date | biblScope | relatedItem | extent | bibl | p)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n45" id="tocto3n45">notesStmt</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: biblFull</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: note</span></p>
  <p class="code"><span xml:lang="en">(note)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n46" id="tocto3n46">orgName</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author editor respStmt</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s email hi lb note pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | lb | pb | anchor | note | email)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n47" id="tocto3n47">p</a></h3>
  <p class="texte"><strong>Attributes</strong>: @rend @rendition @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: desc item label note application availability encodingDesc projectDesc publicationStmt sourceDesc body div front</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s bibl hi lb note pb ptr ref figure anchor code</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note | figure | ref | ptr | bibl | code)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n48" id="tocto3n48">pb</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>s author bibl date desc editor email head hi item label list listBibl name note p q quote ref title cell ab seg affiliation forename orgName persName roleName surname back body div front</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: empty element</span></p>
  <p class="code"><span xml:lang="en">EMPTY</span></p>
  <h3 class="texte"><a href="#tocfrom3n49" id="tocto3n49">persName</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author editor respStmt</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb anchor forename surname</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | s | hi | lb | pb | anchor | note | surname | forename)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n50" id="tocto3n50">profileDesc</a></h3>
  <p class="texte"><strong><span xml:lang="en">Attributes</span></strong><span xml:lang="en">: </span>@xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: teiHeader</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: langUsage textClass</span></p>
  <p class="code"><span xml:lang="en">(langusage | textClass)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n51" id="tocto3n51">projectDesc</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: encodingDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: p ab</span></p>
  <p class="code">((p | ab)+</p>
  <h3 class="texte"><a href="#tocfrom3n52" id="tocto3n52">ptr</a></h3>
  <p class="texte"><strong>Attributes</strong>: @target @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@target:</em> required</span></p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>s author bibl desc editor head hi item note p q quote cell application ab seg surname body div</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: empty element</span></p>
  <p class="code"><span xml:lang="en">EMPTY</span></p>
  <h3 class="texte"><a href="#tocfrom3n53" id="tocto3n53">publicationStmt</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: biblFull fileDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: date p publisher availability idno ab</span></p>
  <p class="code"><span xml:lang="en">((p | ab)+ | (publisher, (date | idno | availability)+))</span></p>
  <h3 class="texte"><a href="#tocfrom3n54" id="tocto3n54">publisher</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: bibl note </span>publicationStmt</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: hi</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n55" id="tocto3n55">pubPlace</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: hi</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n56" id="tocto3n56">q</a></h3>
  <p class="texte"><strong>Attributes</strong>: @rend @rendition @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: body div</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>s hi lb note pb ptr ref figure anchor</p>
  <p class="code"><span xml:lang="en">(text | hi | s | pb | lb | anchor | note | figure | ref | ptr)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n57" id="tocto3n57">quote</a></h3>
  <p class="texte"><strong>Attributes</strong>: @type @subtype @n @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>quote<span xml:lang="en"> body div</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>bibl lb pb ptr quote ref anchor seg</p>
  <p class="code"><span xml:lang="en">(((bibl | lb | pb | anchor | ref | ptr)*, (quote, (bibl | lb | pb | anchor | ref | ptr)*)+) | (seg, (lb |pb |anchor | ref | ptr)*)+)</span></p>
  <h3 class="texte"><a href="#tocfrom3n58" id="tocto3n58">ref</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @subtype @target @type @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><em>@target:</em> required</span></p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>s author bibl desc editor head hi item note p q quote cell application ab seg surname body div</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s hi lb note pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | pb | lb | anchor | note)</span></p>
  <h3 class="texte"><a href="#tocfrom3n59" id="tocto3n59">relatedItem</a></h3>
  <p class="texte"><strong>Attributes</strong>: @subtype @type @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: bibl</span></p>
  <p class="code"><span xml:lang="en">(bibl)</span></p>
  <h3 class="texte"><a href="#tocfrom3n60" id="tocto3n60">rendition</a></h3>
  <p class="texte"><strong>Attributes</strong>: @scheme @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: tagsDecl</span></p>
  <p class="texte"><strong>May contain</strong>: données textuelles uniquement</p>
  <p class="code">(#PCDATA)</p>
  <h3 class="texte"><a href="#tocfrom3n61" id="tocto3n61">resp</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: respStmt</span></p>
  <p class="texte"><strong>May contain</strong>: données textuelles uniquement</p>
  <p class="code">(#PCDATA)</p>
  <h3 class="texte"><a href="#tocfrom3n62" id="tocto3n62">respStmt</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: titleStmt</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: name resp orgName persName</span></p>
  <p class="code"><span xml:lang="en">((resp+, (name | orgName | persName)+) | ((name | orgName | persName)+, resp+))</span></p>
  <h3 class="texte"><a href="#tocfrom3n63" id="tocto3n63">roleName</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>@subtype @type @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author editor</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: s email hi lb note pb anchor</span></p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | s | lb | pb | anchor | note | email)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n64" id="tocto3n64">row</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: table</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: cell</span></p>
  <p class="code"><span xml:lang="en">(cell)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n65" id="tocto3n65">s</a></h3>
  <p class="texte"><strong>Attributes</strong>: @rend @rendition @xml:id @xml:lang</p>
  <p class="texte"><strong><span xml:lang="en">Contained by</span></strong><span xml:lang="en">: </span>author bibl date editor email head hi item name note p q ref title cell ab seg affiliation forename orgName persName roleName</p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>hi lb note pb ptr ref anchor</p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | pb | lb | anchor | note | ref | ptr)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n66" id="tocto3n66">sourceDesc</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: fileDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: p biblFull ab</span></p>
  <p class="code"><span xml:lang="en">((p | ab)+ | biblFull+)</span></p>
  <h3 class="texte"><a href="#tocfrom3n67" id="tocto3n67">surname</a></h3>
  <p class="texte"><strong>Attributes</strong>: @full @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@full:</em> optionnal, closed list of values: yes, abb, init</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: author editor persName</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>hi lb note pb ptr ref anchor</p>
  <p class="code"><span xml:lang="en">(#PCDATA | hi | pb | lb | anchor | note | ref | ptr)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n68" id="tocto3n68">table</a></h3>
  <p class="texte"><strong>Attributes</strong>: @cols @rend @rendition @rows @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: cell body div</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: row</span></p>
  <p class="code"><span xml:lang="en">(row)+</span></p>
  <h3 class="texte"><a href="#tocfrom3n69" id="tocto3n69">tagsDecl</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: encodingDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: rendition</span></p>
  <p class="code">(rendition)*</p>
  <h3 class="texte"><a href="#tocfrom3n70" id="tocto3n70">TEI</a></h3>
  <p class="texte"><strong>Attributes</strong>: @version @xml:id @xml:lang</p>
  <p class="texte"><strong>Contained by:</strong> root element</p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: teiHeader text</span></p>
  <p class="code"><span xml:lang="en">(teiHeader, text)</span></p>
  <h3 class="texte"><a href="#tocfrom3n71" id="tocto3n71">teiHeader</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: TEI</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: fileDesc encodingDesc profileDesc</span></p>
  <p class="code"><span xml:lang="en">(fileDesc, (encodingDesc | profileDesc)*)</span></p>
  <h3 class="texte"><a href="#tocfrom3n72" id="tocto3n72">text</a></h3>
  <p class="texte"><span xml:lang="en"><strong>Attributes</strong>: @xml:id @xml:lang</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: TEI</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: lb pb anchor back body front</span></p>
  <p class="code"><span xml:lang="en">(front?, body, back?)</span></p>
  <h3 class="texte"><a href="#tocfrom3n73" id="tocto3n73">textClass</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: profileDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: keywords</span></p>
  <p class="code"><span xml:lang="en">(keywords)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n74" id="tocto3n74">title</a></h3>
  <p class="texte"><strong>Attributes</strong>: @level @rend @rendition @subtype @type @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><em>@level:</em> optionnal, open list of values: a, j, s, m, u</span></p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: bibl note titleStmt</span></p>
  <p class="texte"><strong><span xml:lang="en">May contain</span></strong><span xml:lang="en">: </span>s hi lb note pb figure anchor</p>
  <p class="code"><span xml:lang="en">(#PCDATA | s | hi | note | lb | pb | anchor | figure)*</span></p>
  <h3 class="texte"><a href="#tocfrom3n75" id="tocto3n75">titleStmt</a></h3>
  <p class="texte"><strong>Attributes</strong>: @xml:id @xml:lang</p>
  <p class="texte"><span xml:lang="en"><strong>Contained by</strong>: biblFull fileDesc</span></p>
  <p class="texte"><span xml:lang="en"><strong>May contain</strong>: author editor respStmt title</span></p>
  <p class="code"><span xml:lang="en">(title+, (author | editor | respStmt)*)</span></p>
  <h1 class="texte"><a href="#tocfrom1n4" id="tocto1n4">List of elements specific to Bilbo</a></h1>
  <ul class="texte">
    <li>
      <p class="texte">abbr</p>
    </li>
    <li>
      <p class="texte">biblScope</p>
    </li>
    <li>
      <p class="texte">edition</p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">extent</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">link</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">meeting</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">nameLink</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">ptr</span></p>
    </li>
    <li>
      <p class="texte">pubPlace</p>
    </li>
    <li>
      <p class="texte">relatedItem</p>
    </li>
  </ul>
  <h1 class="texte"><a href="#tocfrom1n5" id="tocto1n5">List of elements shared with Bilbo</a></h1>
  <ul class="texte">
    <li>
      <p class="texte"><span xml:lang="en">author</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">bibl</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">date</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">editor</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">forename</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">listBibl</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">orgName</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">publisher</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">surname</span></p>
    </li>
    <li>
      <p class="texte"><span xml:lang="en">title</span></p>
    </li>
  </ul>
</div>