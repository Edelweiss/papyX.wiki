## scripts

### 📜 helper

```
<xsl:include href="helper.xsl" />
```

#### hgv and dclp file names

```
papy:folder1000(TM or HGV)
papy:dclpFilePath(TM number)
papy:hgvFilePath(HGV id)
```

#### idp.data idnos

```
<xsl:template name="GET_IDNOS">
    <xsl:call-template name="IDNOS">
        <xsl:with-param name="idp.data" select="'../idp.data/papyri/master'"/>
        <xsl:with-param name="reference" select="'HGV'"/>
    </xsl:call-template>
</xsl:template>
```

Run as a stand-alone to produce an XML file and a CSV version:

XML
```
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/IDNOS.xml -it:GET_IDNOS -xsl:xslt/getIdnos.xsl
```

CSV (run XML first!)
```
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/IDNOS.csv -it:GET_IDNOS -xsl:xslt/getIdnos_csv.xsl
```


#### identity transformation

```
<xsl:result-document href="../data/out.xml" method="xml" media-type="text/xml" indent="yes">
    <xsl:apply-templates select="$epiDoc" mode="copy"/>
</xsl:result-document>
```

#### csv

```
<xsl:call-template name="papy:csvLine">
    <xsl:with-param name="data" select="('string', 1, $variable)"/>
</xsl:call-template>
```

#### range

```
papy:range($from, $to)
```

### 📜 update images
⚠️ ACHTUNG: Benutzt keinen echten FODS-Reader! Spalten müssen gefüllt und horizontal aneinandergrenzende Zelleninhalte müssen verschieden sein.

| Parameter         | Description | Default | Example  |
| ----------------- |:-------------| -----:| -----:|
| **DATA_FILE**     | FODS document containing TM number or HGV number and the corresponding image urls | *../data/imageUrls.fods* | *../data/imageUrls.fods* or *../data/Gießen.fods* |
| **TABLE**         | name of the table or tab which contains the image urls | *images* | *Tabelle 1* or *listFromMicucci* |
| **ID_COLUMN**     | number of the column containing the id (i.e. HGV or TM numbers) | *1*  | *1* |
| **URL_COLUMN**    | number of the column containing the image urls (i.e. the http or https links); note: this column can now contain multiple URLs separated by comma | *2* | *4* |
| **IDENTIFIER**    | whether id represents HGV or TM number | *HGV* | *HGV* or *TM* |
| **HEADER**        | number of header lines in the input document | *1* | *0*, *1*, *2* |
| **KILL_URL**      | all figure graphic urls containing this string will be dropped during id transformation | none | *http* or *bl.uk.manuscript* |

sample commands to run script

```
java -Xms1024m -Xmx2536m net.sf.saxon.Transform -o:../data/updateImageUrls.csv -it:UPDATE_IMAGES -xsl:updateImageUrls.xsl DATA_FILE=../data/Gießen.fods KILL_URL=digibib.ub.uni-giessen.de > updateImageUrls 2>&1

java -Xms1024m -Xmx2536m net.sf.saxon.Transform -o:../data/updateImageUrls.csv -it:UPDATE_IMAGES -xsl:updateImageUrls.xsl DATA_FILE=../data/newBritishLibraryLinks.fods KILL_URL=bl.uk/manuscripts/FullDisplay TABLE=listFromMicucci ID_COLUMN=3 URL_COLUMN=5 IDENTIFIER=TM HEADER=2

java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/IDNOS.xml -it:GET_IDNOS -xsl:xslt/008_getIdnos.xsl
```

### 📜 delete images

using the script for updating images

```
java -Xms1024m -Xmx2536m net.sf.saxon.Transform -o:../data/updateImageUrls.csv -it:DELETE_IMAGES -xsl:updateImageUrls.xsl DATA_FILE=../data/EMPTY.fods KILL_URL=163.1.169.40/cgi-bin/library
```

### 📜 pylon2csv (BOEP)

#### ❶ prep

as a preparation for importing Pylon/BOEP data into Beehive

you need
* a biblio id (e.g. 97060 for BOEP 12 [https://papyri.info/biblio/97060])
* a compilation id (e.g. 33 for BOEP 12 [beehive.compilation::id])

create new compilation in Beehive

```sql
SELECT * FROM `compilation` WHERE `collection` LIKE '%BOEP%' 

INSERT INTO `compilation` (`id`, `volume`, `start`, `end`, `publication`, `fascicle`, `title`, `collection`, `item`, `short`) VALUES (NULL, '1120', '2024-12-01', '2024-12-01', '2024-12-01', NULL, 'Bulletin of Online Emendations to Papyri 12', 'BOEP', '12', 'BOEP 12'); 
```
#### ❷ update beehive::register

[…](https://github.com/Edelweiss/beehive/wiki/Register)

#### ❸ update lookup files for register and edition

update ```BEEHIVE_REGISTER.xml``` in ```papyX/data```

```sql
SELECT CONCAT_WS('', '<register id="', id, '" tm="', tm, '" hgv="', hgv, '" ddb="', ddb, '" dclp="', dclp, '"/>') FROM `register`;
```

BEEHIVE_REGISTER.xml

```xml
<list>
    <register id="1" tm="1" hgv="1" ddb="p.adl;;G2" dclp=""/>
    <register id="2" tm="10" hgv="10" ddb="p.adl;;G10" dclp=""/>
    <register id="3" tm="100" hgv="100" ddb="p.stras;2;83" dclp=""/>

    <!-- ... -->

    <register id="85334" tm="702430" hgv="" ddb="" dclp="tm;;702430"/>
    <register id="85335" tm="786064" hgv="" ddb="" dclp="psi;17;1673"/>
    <register id="85336" tm="64525" hgv="64525" ddb="mper.ns;13;7" dclp="tm;;64525"/>
</list>

```
update ```BEEHIVE_EDITON.xml``` in ```papyX/data```

```sql
SELECT CONCAT_WS('', '<edition id="', id, '" title="', title, '"/>') FROM `edition`;
```

BEEHIVE_EDITION.xml

```xml
<list>
    <edition id="1" title="Allgemeines"/>
    <edition id="2" title="P. Aberd."/>
    <edition id="731" title="P. Baden 1"/>
    <edition id="3" title="P. Abinn."/>
    <edition id="4" title="P. Achmîm"/>
    <!-- -->
    <edition id="715" title="ZPE 200"/>
    <edition id="703" title="ZPE 202"/>
    <edition id="704" title="ZPE 203"/>
    <edition id="740" title="Trismegistos"/>
</list>
```

#### ❹ run conversion script

place ```pylon.xml``` in data folder of papyX project and run script

```
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/pylon2csv.csv -it:PYLONxCSV  -xsl:xslt/pylon2csv.xsl SOURCE=97060 COMPILATION_ID=33
```


### 📜 xpath replacement (Pylon)

⚠️ Benötigt Saxon 12 für ```XSL:EVALUATE``` (bwz. >10, 9 ging hat die xpath reflection API nicht gereicht)

place ```editorial.xml``` in data folder of papyX project and run script

```xml
            <div type="corrections">
                <list>
                    <item n="1"><!-- Datei 1 -->
                        <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.1.xml"/>
                        <list type="replacements">
                            <item n="1"><!-- Replacement 1.1 -->
                                <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.1.xml#//div[@n='r']/ab/node()[preceding-sibling::lb[@n='16']][following-sibling::lb[@n='17']]"/>
                                <p change="replacement"><lb n="16" break="no"/>ψαι αὐτῷ τὰ περὶ τῆς πολέως <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §6"><choice><reg>Κυνῶν</reg><orig><unclear>Κ</unclear>υνῶγ</orig></choice></lem><rdg><supplied reason="lost">ἐ</supplied>κ <choice><reg><supplied reason="omitted">κ</supplied>οινοῦ</reg><orig>υνοῦ</orig></choice></rdg></app> καὶ ὁ ἄρτος εἰ ἀναρπάζεται.

    </p>
                            </item>
                            <item n="2"><!-- Replacement 1.2 -->
                                <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.1.xml#//div[@n='r']/ab/node()[preceding-sibling::lb[@n='23']][following-sibling::lb[@n='24']]"/>
                                <p change="replacement"><lb n="23"/>αὐτὰς, ἐὰν μή σοι ἦν ἐκεῖνος, <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §10">πλήρης</lem><rdg>πειρῇς</rdg></app> δοῦσ<unclear>α</unclear><supplied reason="lost">τὸ</supplied>ν <choice><reg>σῖτον</reg><orig>σεῖτ<supplied reason="lost">ο</supplied>ν</orig></choice>. 

    </p>
                            </item>
                        </list>
                    </item>
                    
                    <item n="2"><!-- Datei 2 -->
                        <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.9.xml"/>
                        <list type="replacements">
                            <item n="1"><!-- Replacement 2.1 -->
                                <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.9.xml#//ab/node()[preceding-sibling::lb[@n='8']][following-sibling::lb[@n='9']]"/>
                                <p change="replacement"><lb n="8"/>ὁ τοῦ <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §12"><unclear>Φ</unclear>λαυίου</lem><rdg><unclear>Σ</unclear><supplied reason="lost">ε</supplied>λευίου</rdg></app> καὶ Ἄγαθος ὁ ἡμέτερος ἅμα τοῖς 

    </p>
                            </item>
                            <item n="2"><!-- Replacement 2.2 -->
                                <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.9.xml#//ab/node()[preceding-sibling::lb[@n='18']][following-sibling::lb[@n='20']]"/>
                                <p change="replacement"><lb n="18"/>οἴνου <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §18"><choice><reg>χρύσινον</reg><orig>χρυσίνων</orig></choice></lem><rdg>χρυσίνων</rdg></app> <num value="4">τεσσάρων</num> <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §18"><choice><reg>διζῴδον</reg><orig>διζόͅτων</orig></choice></lem><rdg><choice><reg>διζῴδων</reg><orig>διζόͅτων</orig></choice></rdg></app> <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §18"><choice><reg>παλαιοχάρακτον</reg><orig>παλεοχαράκτων</orig></choice></lem><rdg><choice><reg>παλαιοχαράκτων</reg><orig>παλεοχαράκτων</orig></choice></rdg></app>, 

    <lb n="19"/><app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §17">ἕνα</lem><rdg>ἵνα</rdg></app> <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §22"><choice><reg><app type="alternative"><lem>προτρέψομαι</lem><rdg>προτρέπομαι</rdg></app></reg><orig>προτρέψημαι</orig></choice></lem><rdg>προτρέψῃ με</rdg></app> ἐν τούτῳ πυκνῶς <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §24"><choice><reg>τὴν</reg><orig>τῇ</orig></choice></lem><rdg>τῇ</rdg></app> <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §24"><choice><reg>λογιότητά</reg><orig>λογιότητί</orig></choice></lem><rdg>λογιότητί</rdg></app> 

    </p>
                            </item>
                            <item n="3"><!-- Replacement 2.3 -->
                                <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.9.xml#//ab/node()[preceding-sibling::lb[@n='22']][following-sibling::lb[@n='23']]"/>
                                <p change="replacement"><lb n="22" break="no"/>νοια <choice><reg>διαφυλάξειεν</reg><orig>διαφυλάξιεν</orig></choice> <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §7">εὐτελῆ</lem><rdg>εὐπετῆ</rdg></app> βίον 

    </p>
                            </item>
                        </list>
                    </item>
                </list>
            </div>
```

⚠️ Alles, was zwischen ```<p change="replacement">```und ```</p>``` muss exakt so notiert werden, wie es am Ende im Dokument erscheinen soll, inklusive Umbrüchen, Einrückungen und Leerzeichen. Siehe z.B. die Leerzeile hinter einer tei:lb-Zeile. Oder die Einrückung eines tei:lb-Tags wie lb no. 19 bei Replacement 2.2.

run script
```bash
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/xpathReplacement.csv -it:APPLY_CHANGES  -xsl:xslt/xpathReplacement.xsl
```