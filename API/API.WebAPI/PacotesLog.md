# Pacotes Log4Net e Integração com Elasticsearch

Para configurar o **log4net** para enviar os logs diretamente para o **Elasticsearch** e **Kibana**, instale os seguintes pacotes na raiz do seu projeto `API.WebAPI`:

```powershell
dotnet add package log4net
dotnet add package Microsoft.Extensions.Logging.Log4Net.AspNetCore
dotnet add package log4net.ElasticSearch
```

Esses pacotes garantem que os logs da aplicação configurados no arquivo `log4net.config` sejam enviados para sua instância do Elasticsearch que está sendo executada no Docker.
