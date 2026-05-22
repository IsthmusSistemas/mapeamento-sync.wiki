# Processo ETL entre ERP Winthor & plataforma Isthmus Omni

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
    Start(("Início")) --> POST["POST api/extractor/ExtractorController/extract<br>(ExtractorMonolito)"]
    
    POST -->|Disparo RabbitMQ| ExtMonProc["IExtractorProcessadorService.Processar<br>(ExtractorMonolito)"]
    
    ExtMonProc -->|Trigger de Extração| ExtWinAPI["API / RabbitMQ<br>(ExtractorWinthor)"]
    
    subgraph Extract & Transform
        ExtWinAPI -->|Conexão Direta| DB_ERP[("Winthor ERP Database")]
        DB_ERP -->|Retorno de Dados| ExtWinAPI
        ExtWinAPI -->|Mapeamento ERP -> B2B| Mappers["Classes Mappers<br>(ExtractorWinthor)"]
    end
    
    Mappers -->|Publicação de Dados Transf.| Rabbit["Fila RabbitMQ<br>(Broker de Mensageria)"]
    
    Rabbit -->|Consumo de Mensagens| Loader["ILoaderProcessadorService.Processar<br>(LoaderMonolito)"]
    
    subgraph Load
        Loader --> LoadersServices["Serviços de Loader<br>(LoaderMonolito)"]
        LoadersServices --> DB_B2B[("B2B Database")]
    end
```

### 3.2 Fluxo de Extract e Transform
Focado unicamente nas operações de extração e mapeamento que acontecem dentro do componente `ExtractorWinthor`.

```mermaid
flowchart TD
    Trigger(("Requisição HTTP<br>ou<br>Mensagem RabbitMQ")) --> ExtCtrl["ExtractorWinthorController.Extract<br>ou<br>IExtractProcessadorService.Processar"]
    
    ExtCtrl --> Consultas["Classes de Consulta ERP<br>(Ex: ConsultaClienteErp.cs)"]
    Consultas --> DB[("Banco de Dados<br>ERP Winthor")]
    DB -->|Leitura de Tabelas| ModelsErp["Modelos Brutos<br>Formato Winthor"]
    
    ModelsErp --> Mappers["Classes de Transformação<br>(Ex: ClienteErpMapper.cs)"]
    Mappers --> ModelsB2B["Modelos Transformados<br>Formato Padrão B2B"]
    
    ModelsB2B --> Fila(("Fila RabbitMQ<br>Envio ao Loader"))
```

### 3.3 Fluxo de Load
Focado unicamente nas operações de persistência e persistência que acontecem dentro do componente `LoaderMonolito`.

```mermaid
flowchart TD
    Fila(("Fila RabbitMQ<br>Dados Transformados")) --> Processador["ILoaderProcessadorService.Processar<br>(Background Service)"]
    
    Processador --> Router{"Roteamento<br>por Entidade"}
    
    Router -->|Cliente| LoaderA["ClienteLoaderService"]
    Router -->|Produto| LoaderB["ProdutoLoaderService"]
    Router -->|Outros| LoaderN["...LoaderService"]
    
    LoaderA --> DB[("Banco de Dados<br>Plataforma B2B")]
    LoaderB --> DB
    LoaderN --> DB
```
