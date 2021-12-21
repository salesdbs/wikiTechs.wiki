# Oracle Integration Cloud

Oracle Integration Cloud (OIC) é uma plataforma que se integra em aplicativos na nuvem e no local. Ele simplifica a conectividade entre os principais aplicativos corporativos de terceiros e os aplicativos *on-premises*. A plataforma oferece segurança de nível empresarial, sem necessidade de codificação manual e recursos de governança

**Links úteis:**

* [APIs REST para integração na Oracle](https://docs.oracle.com/en/cloud/paas/integration-cloud/rest-api/WhatsNew.html) (em inglês).

* [Create a SOAP Service in OIC](https://www.youtube.com/watch?v=5aeUSCKZt-I) (em inglês).

<br/>

## Oracle ERP

O Oracle Enterprise Resource Planning Cloud é um conjunto de aplicativos de software ERP baseado em nuvem introduzido pela Oracle Corporation em 2012. O Oracle ERP Cloud gerencia funções corporativas, incluindo contabilidade, gerenciamento financeiro, gerenciamento de projetos e compras.

### Operações CRUD padrão (SOAP Web Services em Oracle Applications Cloud)
Esta tabela lista as operações padrão de criação, leitura, atualização e exclusão (CRUD) para um serviço de objeto de negócios.

Operation	|	Method Name	|	Description
-----	|	-----	|	-----
create Operation	|	createServiceDataObjectName	|	Creates a service data object and its descendants.
delete Operation	|	deleteServiceDataObjectName	|	Deletes a business object.
get Operation	|	getServiceDataObjectName	|	Retrieves a single business object by the primary key.
find Operation	|	findServiceDataObjectName	|	Finds and returns a list of business objects that meet the specified search criteria.
find by additional predefined search criteria Operation	|	findServiceDataObjectNameSearchCriteriaName	|	Finds and returns a list of business objects that meet the specified search criteria and the additional predefined search criteria.
update Operation	|	updateServiceDataObjectName	|	Updates a business object.
merge Operation	|	mergeServiceDataObjectName	|	Updates a business object, if it exists. Otherwise creates a new business object.
process Operation	|	processServiceDataObjectName	|	Performs create, update, delete, or merge operation on a list of business objects. The specified operation is applied to all the objects in a given list.
process change summary Operation	|	processCSServiceDataObjectName	|	Performs create, update, or delete operations on a list of business objects. Allows you to specify different operations for different objects.

Clique [aqui](https://docs.oracle.com/en/cloud/saas/sales/21d/oesws/Standard-CRUD-Operations.html#StandardCRUDOperations-D21D8EE2) para ler a Documentação oficial.


**Links úteis:**

* [Sobre Web Services SOAP na Oracle Applications Cloud](https://docs.oracle.com/en/cloud/saas/sales/21d/oesws/About-Oracle-Applications-Cloud-Web-Services.html#AboutOracleApplicationsCloudWebServ-CAF00B9F) (em inglês).