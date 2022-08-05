# Xpath tips&tricks


## 2 Contém

 - 2.1 Opcao 1
/nssrcmpr:execute/ns25:request-wrapper/ns25:Transacao/ns25:LinhaTransacao[1]/ns25:impostos/ns25:taxRateCode[**contains(text(),'IOF')**]

 - 2.2 Opcao 2
string-length($getAccountOwners/nsmpr45:executeResponse/nsmpr18:response-wrapper/nsmpr18:items**[nsmpr18:AccountOwnerPartyIdentifier[contains(text(),/ns7:execute/nsmpr30:request-wrapper/nsmpr30:updateSupplier/nsmpr30:SupplierPartyId)]]**/nsmpr18:AccountOwnerPartyIdentifier) > 0
