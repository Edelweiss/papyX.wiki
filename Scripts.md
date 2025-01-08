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
| **URL_COLUMN**    | number of the column containing the image urls (i.e. the http or https links) | *2* | *4* |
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
SELECT * FROM `compilation` WHERE `collection` LIKE 'BOEP' 

INSERT INTO `compilation` (`id`, `volume`, `start`, `end`, `publication`, `fascicle`, `title`, `collection`, `item`, `short`) VALUES (NULL, '1120', '2024-12-01', '2024-12-01', '2024-12-01', NULL, 'Bulletin of Online Emendations to Papyri 12', 'BOEP', '12', 'BOEP 12'); 
```
#### ❷ update beehive::register
…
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
                    <!-- Stützpunkte: container (div) start (lb, z.B. 16, inklusive) stop (lb, z.B. 17, exclusive) -->
                    <item n="1">
                        <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.1.xml"/>
                        <list type="replacements">
                            <item n="1">
                                <ref target="https://github.com/papyri/idp.data/blame/master/DDB_EpiDoc_XML/p.ross.georg/p.ross.georg.3/p.ross.georg.3.1.xml#//div[@n='r']/ab/node()[preceding-sibling::lb[@n='16']][following-sibling::lb[@n='17']]"/>
                                <p change="replacement"><lb n="16" break="no"/>ψαι αὐτῷ τὰ περὶ τῆς πολέως <app type="editorial"><lem resp="E. Chepel, Pylon 6 (2024) 4 §6"><choice><reg>Κυνῶν</reg><orig><unclear>Κ</unclear>υνῶγ</orig></choice></lem><rdg><supplied reason="lost">ἐ</supplied>κ <choice><reg><supplied reason="omitted">κ</supplied>οινοῦ</reg><orig>υνοῦ</orig></choice></rdg></app> καὶ ὁ ἄρτος εἰ ἀναρπάζεται.

    </p>
                            </item>
                        </list>
                    </item>
                </list>
            </div>
```

run script
```bash
java -Xms512m -Xmx1536m net.sf.saxon.Transform -o:data/xpathReplacement.csv -it:APPLY_CHANGES  -xsl:xslt/xpathReplacement.xsl
```