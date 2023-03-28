
# Inserindo valores de Nós de fontes diferentes

Considerando valor de dois xmls para montar um terceiro xml de saída com o seguinte cenário:

- Trazer no valor de cada atributo ```"intended_use_code"```(XML2) que tenha o atributo ```"line_number"```(XML2) iqual ao ```LineNumber"```(XML1) em um terceiro xml de saida(XML de saida)

Exemplo de uma Requisição

- Ex1:

```json
{
  "id_log_ref": "(TST 01)",
  "purchase_order": "OC1234ABC",
  "items": [{
    "line_number": 1,
    "intended_use_code": "COMPRA IND ST_C ICMS C"
  }, {
    "line_number": 2,
    "intended_use_code": "COMPRA IND ST_C ICMS C"
  }]
}
```

- Ex2:
  
```json
{
    "id_log_ref": "(TST 02)",
    "purchase_order": "OC5678DEF",
    "items": [
        {
            "line_number": 1,
            "intended_use_code": "AGUA_S ICMS S P/C"
        }
    ]
}
```

## XML1

```xml
<response-wrapper>
    <items>
        <POHeaderId>300000120216252</POHeaderId>
        <OrderNumber>OC1234ABC</OrderNumber>
        <SoldToLegalEntityId>300000056396684</SoldToLegalEntityId>
        <lines>
            <POLineId>300000120216253</POLineId>
            <POHeaderId>300000120216252</POHeaderId>
            <LineNumber>2</LineNumber>
            <OrderNumber>OC1234ABC</OrderNumber>
            <schedules>
                <LineLocationId>LINHA 2 SCH 1</LineLocationId>
                <POLineId>300000120216253</POLineId>
                <POHeaderId>300000120216252</POHeaderId>
                <ScheduleNumber>1</ScheduleNumber>
            </schedules>
          <schedules>
                <LineLocationId>Linha 2 SCH 2</LineLocationId>
                <POLineId>300000120216253</POLineId>
                <POHeaderId>300000120216252</POHeaderId>
                <ScheduleNumber>1</ScheduleNumber>
            </schedules>
        </lines>
        <lines>
            <POLineId>300000120216256</POLineId>
            <POHeaderId>300000120216252</POHeaderId>
            <LineNumber>1</LineNumber>
            <OrderNumber>OC1234ABC</OrderNumber>
            <schedules>
                <LineLocationId>LINHA 1 SCH 1</LineLocationId>
                <POLineId>300000120216256</POLineId>
                <POHeaderId>300000120216252</POHeaderId>
                <ScheduleNumber>1</ScheduleNumber>
            </schedules>
        </lines>
        <lines>
            <POLineId>300000120216259</POLineId>
            <POHeaderId>300000120216252</POHeaderId>
            <LineNumber>3</LineNumber>
            <OrderNumber>OC1234ABC</OrderNumber>
            <schedules>
                <LineLocationId>LINHA 3 SCH 1</LineLocationId>
                <POLineId>300000120216259</POLineId>
                <POHeaderId>300000120216252</POHeaderId>
                <ScheduleNumber>1</ScheduleNumber>
            </schedules>
        </lines>
    </items>
</response-wrapper>
```

## XML2

```xml
<request-wrapper>
  <id_log_ref>Identificador a ser utilizado no log da API do lado do Oracle</id_log_ref>
  <purchase_order>OC1234ABC</purchase_order> 
  <items>
    <line_number>1</line_number>
    <intended_use_code>COMPRA IND ST_C ICMS C</intended_use_code>
  </items>
  <items>
    <line_number>2</line_number>
    <intended_use_code>L2 COMPRA IND ST_C ICMS C</intended_use_code>
  </items>
</request-wrapper>
```

A instrunção xslt abaixo nao traz o valor para "<tns:IntendedUse/>".

```xml
<xsl:for-each select="/response-wrapper/items/lines[/LineNumber = request-wrapper/items/line_number]">
<xsl:for-each select="schedules[../LineNumber = /nssrcmpr:execute/request-wrapper/items/line_number]">
<tns:ScheduleNumber>
    <xsl:value-of select="ScheduleNumber"/>
</tns:ScheduleNumber>
<tns:IntendedUse>
    <xsl:value-of select="/request-wrapper/items/intended_use_code[/request-wrapper/items/line_number = ../LineNumber]"/>
</tns:IntendedUse>
</xsl:for-each>
</xsl:for-each>
```

## SOLUCAO

Para trazer no valor de cada ```"request-wrapper/items/intended_use_code"``` que tenha o ```"request-wrapper/purchase_order/items/line_number"``` iqual ao ```"response-wrapper/items/lines/LineNumber"``` na tag ```"tns:IntendedUse"```

- Usar variaveis:
  
```xml  
<xsl:variable name="line_number" select="ns44:LineNumber"/>
<xsl:variable name="v_POLineId" select="ns44:POLineId"/>
```

- Mapper

```xml
<xsl:for-each select="/response-wrapper/items/lines[LineNumber = /request-wrapper/items/line_number]">
<xsl:variable name="line_number" select="ns44:LineNumber"/>
<xsl:variable name="v_POLineId" select="ns44:POLineId"/>
  <xsl:for-each select="schedules[../LineNumber = /request-wrapper/items/line_number]">
    <tns:ScheduleNumber>
      <xsl:value-of select="ScheduleNumber"/>
    </tns:ScheduleNumber>
    <tns:IntendedUse>
      <xsl:value-of select="/request-wrapper/items[line_number = $line_number]/intended_use_code"/>
    </tns:IntendedUse>
  </xsl:for-each>
</xsl:for-each>
```
