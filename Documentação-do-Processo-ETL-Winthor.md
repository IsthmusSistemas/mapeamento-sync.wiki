# Documentação do Processo ETL Winthor

Esta documentação descreve de forma detalhada o processo ETL (Extract, Transform, Load) entre o ERP Winthor e a plataforma B2B, com base no código-fonte e serviços identificados.

## 1. Visão Geral do Fluxo

O projeto "ETL Winthor" tem como objetivo sincronizar dados do ERP Winthor (origem) para o banco de dados do B2B (destino). A arquitetura é dividida em três componentes principais:

1. **ExtractorMonolito:** O controlador principal da operação. Ele expõe a rota inicial de disparo e coordena a comunicação do processo utilizando RabbitMQ.
2. **ExtractorWinthor:** O serviço responsável pela **extração** (conexão direta com o banco do ERP via classes de `Consulta*Erp.cs`) e **transformação** (conversão do formato original do ERP para o formato padrão do B2B via classes `*Mapper.cs`).
3. **LoaderMonolito:** O serviço responsável por fazer a **carga** (Load), recebendo os dados já transformados de filas RabbitMQ e persistindo-os no banco de dados da plataforma B2B via classes `*LoaderService.cs`.

## 2. Entidades Processadas

Abaixo estão listadas as entidades identificadas no fluxo, extraídas do ERP e gravadas na plataforma B2B.

### 2.1 Entidades Extraídas do ERP Winthor (Origem)
O `ExtractorWinthor` consulta as seguintes entidades diretamente do Winthor:

- AlvaraProduto (Modulo23 e PCProdut)
- CestaBasica
- Cidade
- Cliente
- ClienteEndereco
- ClienteFilial
- ClientePlanoPagamento
- ClienteRegiao
- ClienteVendedor
- ClienteVendedorLinhaProd
- Cobranca
- DetalhesProduto
- Embalagem
- Estoque
- Filial
- FilialRetiraFornecedor
- Fornecedor
- Gerente
- LinhaPrazo
- LinhaPrazoCliente
- Marca
- Organizacao
- PlanoPagamento
- PlanoPagamentoRestricao
- Praca
- Produto
- ProdutoMultiplo
- ProdutoSubSelectForaLinha
- RamoAtividade
- Rede
- Regiao
- RestricaoVenda
- SacAssunto
- SacChamado
- SacItemChamado
- SacMotivo
- SacNivel
- Supervisor
- Transportadora
- Vendedor
- VendedorDepartamentoSecao
- VendedorFornecedor

### 2.2 Entidades Gravadas no B2B (Destino)
O `LoaderMonolito` intercepta as mensagens do RabbitMQ e persiste no B2B as seguintes entidades transformadas:

- AlvaraProduto
- CestaBasica
- Cidade
- Cliente
- ClienteEndereco
- ClienteFilial
- ClientePlanoPagamento
- ClienteRegiao
- ClienteVendedores
- Cobranca
- DetalhesProduto
- Embalagem
- Estoque
- Filial
- FilialRetiraFornecedor
- Fornecedor
- Gerente
- LinhaPrazo
- LinhaPrazoCliente
- Marca
- OrganizacaoMenu *(equivalente a Organizacao)*
- PlanoPagamento
- PlanoPagamentoRestricao
- Praca
- Produto
- ProdutoMultiplo
- ProdutoSubSelectForaLinha
- RamoAtividade
- Rede
- Regiao
- RepresentanteCliente *(relacionado a vendedores e clientes)*
- RestricaoVenda
- SacAssunto
- SacChamado
- SacItemChamado
- SacMotivo
- SacNivel
- Supervisor
- Transportadora
- Vendedor
- VendedorDepartamentoSecao
- VendedorFornecedor

---

## 3. Fluxos Visuais (Mermaid)

### 3.1 Fluxo Geral
Cobre todo o processo ETL, destacando as três peças e a ligação entre elas.

```mermaid
flowchart TD
    Start((Início)) --> POST[POST api/extractor/ExtractorController/extract\n(ExtractorMonolito)]
    
    POST -->|Disparo RabbitMQ| ExtMonProc[IExtractorProcessadorService.Processar\n(ExtractorMonolito)]
    
    ExtMonProc -->|Trigger de Extração| ExtWinAPI[API / RabbitMQ\n(ExtractorWinthor)]
    
    subgraph Extract & Transform
        ExtWinAPI -->|Conexão Direta| DB_ERP[(Winthor ERP Database)]
        DB_ERP -->|Retorno de Dados| ExtWinAPI
        ExtWinAPI -->|Mapeamento ERP -> B2B| Mappers[Classes Mappers\n(ExtractorWinthor)]
    end
    
    Mappers -->|Publicação de Dados Transf.| Rabbit[Fila RabbitMQ\n(Broker de Mensageria)]
    
    Rabbit -->|Consumo de Mensagens| Loader[ILoaderProcessadorService.Processar\n(LoaderMonolito)]
    
    subgraph Load
        Loader --> LoadersServices[Serviços de Loader\n(LoaderMonolito)]
        LoadersServices --> DB_B2B[(B2B Database)]
    end
```

### 3.2 Fluxo de Extract e Transform
Focado unicamente nas operações de extração e mapeamento que acontecem dentro do componente `ExtractorWinthor`.

```mermaid
flowchart TD
    Trigger((Requisição HTTP\nou\nMensagem RabbitMQ)) --> ExtCtrl[ExtractorWinthorController.Extract\nou\nIExtractProcessadorService.Processar]
    
    ExtCtrl --> Consultas[Classes de Consulta ERP\n(Ex: ConsultaClienteErp.cs)]
    Consultas --> DB[(Banco de Dados\nERP Winthor)]
    DB -->|Leitura de Tabelas| ModelsErp[Modelos Brutos\nFormato Winthor]
    
    ModelsErp --> Mappers[Classes de Transformação\n(Ex: ClienteErpMapper.cs)]
    Mappers --> ModelsB2B[Modelos Transformados\nFormato Padrão B2B]
    
    ModelsB2B --> Fila((Fila RabbitMQ\nEnvio ao Loader))
```

### 3.3 Fluxo de Load
Focado unicamente nas operações de persistência e persistência que acontecem dentro do componente `LoaderMonolito`.

```mermaid
flowchart TD
    Fila((Fila RabbitMQ\nDados Transformados)) --> Processador[ILoaderProcessadorService.Processar\n(Background Service)]
    
    Processador --> Router{Roteamento\npor Entidade}
    
    Router -->|Cliente| LoaderA[ClienteLoaderService]
    Router -->|Produto| LoaderB[ProdutoLoaderService]
    Router -->|Outros| LoaderN[...LoaderService]
    
    LoaderA --> DB[(Banco de Dados\nPlataforma B2B)]
    LoaderB --> DB
    LoaderN --> DB
```
