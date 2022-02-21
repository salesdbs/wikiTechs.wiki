# Oracle Integration Cloud

Oracle Integration Cloud (OIC) é uma plataforma que se integra em aplicativos na nuvem e no local. Ele simplifica a conectividade entre os principais aplicativos corporativos de terceiros e os aplicativos *on-premises*. A plataforma oferece segurança de nível empresarial, sem necessidade de codificação manual e recursos de governança.

* [Estimador de custos](https://www.oracle.com/br/cloud/cost-estimator.html)

**Links úteis:**

* [Learn OIC](https://learn.oracle.com/ols/course/application-integration-on-oracle-cloud/35644/78611/107483)
* [APIs REST para integração na Oracle](https://docs.oracle.com/en/cloud/paas/integration-cloud/rest-api/WhatsNew.html) (em inglês).
* [cURL Access](https://docs.oracle.com/en/cloud/paas/integration-cloud/rest-api/UsecURL.html)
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

* [Create a CustomerAccount including CustomerAccountSite and CustomerAccountSiteUse](https://docs.oracle.com/en/cloud/saas/sales/21d/oesws/Create-CustomerAccount-including-CustomerAccountSite-and-CustomerAccountSiteUse.html#topic_vyw_hlq_zqb) (em inglês).

* [Create a CustomerAccount including CustomerAccountSite and CustomerAccountSiteUse](https://docs.oracle.com/en/cloud/saas/sales/21d/oesws/Create-CustomerAccount-including-CustomerAccountSite-and-CustomerAccountSiteUse.html#topic_vyw_hlq_zqb) (em inglês).

* [Publish and Subscribe to the Oracle Cloud Infrastructure Streaming Service](https://docs.oracle.com/en/cloud/paas/integration-cloud/int-get-started/publish-and-subscribe-oracle-cloud-infrastructure-streaming.html)

* [Enterprise Messaging Recipes](https://docs.oracle.com/en/cloud/paas/integration-cloud/int-get-started/enterprise-messaging-recipes.html)

* [Crie uma CustomerAccount incluindo CustomerAccountSite e CustomerAccountSiteUse](https://docs.oracle.com/en/cloud/saas/sales/21d/oesws/Create-CustomerAccount-including-CustomerAccountSite-and-CustomerAccountSiteUse.html#topic_vyw_hlq_zqb)

* [Diferença entre Oracle Fusion Middleware e Oracle Fusion Applications](https://www.fusionduniya.com/blog/fusion-financials/oracle-fusion-applications/)


## OAuth

**Links úteis:**

* [Use autenticação OAuth para APIs REST](https://docs.oracle.com/en/cloud/paas/integration-cloud/integration-cloud-auton/use-oauth-authentication-rest-apis.html)
    * [Segurança, autenticação e autorização](https://docs.oracle.com/en/cloud/paas/integration-cloud/rest-api/Authentication.html)
* []()
* []()

## Conectores

### MySQL

Para configurar um conector MySQL, são necessários os dados básicos acerca do banco (host, porta, usuário, senha, etc.),
bem como configurar um **Grupo de Agentes (Agent Group)**.

Abaixo segue um tutorial completo de como configurar uma conexão MySQL e um Agent Group:

[![Watch the video](https://img.youtube.com/vi/EAGdPMLV4zg/maxresdefault.jpg)](https://www.youtube.com/watch?v=EAGdPMLV4zg)

Se preferir, use
a [documentação oficial da OIC](https://docs.oracle.com/en/cloud/paas/integration-cloud/integrations-user/manage-agent-group-and-premises-connectivity-agent.html)
para configurar um Agent Group. Configurar uma conexão MySQL é tão simples quanto em qualquer outro lugar.

Clique [aqui](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqbjBiRGJ5cVdBbEdpd01xb3N6Z1BKejI2eWpqUXxBQ3Jtc0ttV01YRy1QanZsXzdSbWRIbmxfSk4zb19sclZWREJZZHM3MkY3a0Qyb0V6alYtSDFUdHd3Ty1xYVVCTzFwaW1XM1dhcXhYb01LcVpfdEM5S0RsZ2JPSXEyUFhPWE9zNHJoaVJaQzQzZUxsSk5MczlUVQ&q=https%3A%2F%2Fdownloads.mysql.com%2Farchives%2Fget%2Fp%2F3%2Ffile%2Fmysql-connector-java-5.1.22.zip)
para baixar o MySQL Connector Java 5.1.22, caso não tenha visto no vídeo.