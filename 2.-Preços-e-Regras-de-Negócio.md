# Documentação do Fluxo de Obtenção de Preços e Regras de Negócio (B2B)

Este documento descreve detalhadamente o fluxo de obtenção de preços, impostos, promoções, restrições e estoque para os clientes B2B na plataforma IsthmusWinthor. Estas informações são resgatadas do ERP (focando no Winthor) e mantidas em cache no Redis para melhoria de desempenho, assegurando dados em tempo real.

---

## 1. Fluxo Geral

A obtenção dos preços (`ProdutoService.ObterPrecos`) orquestra diversas regras de negócio sequenciais. O objetivo é mesclar o estado do cache com as requisições em tempo real ao ERP para calcular o preço final aplicável ao cliente.

### Ordem Sequencial do Fluxo
1. **Pesquisa Inicial de Produtos**: Resgata os produtos via Id e aplica um filtro prévio garantindo que tenham estoque total superior a 0.
2. **Filtro de Restrição de Vendas**: Remove da busca produtos com a flag `ProibidoVenda` igual a `true`.
3. **Recuperação via Cache**: Tenta buscar os preços de todos os produtos no Redis (`ICachePrecoProdutoService.Obter`).
4. **Busca Online (ERP)**: Para os produtos não encontrados no cache, inicia uma comunicação online.
   - Resgata o preço base do ERP, lidando com lógicas de Cesta Básica.
   - Calcula as taxas comerciais iniciais.
   - Calcula as Tributações Base.
   - Aplica os Acordos de Parceria.
   - Obtém as Campanhas (Promoções) e as aplica aos preços.
   - Recalcula a tributação focada sobre os novos preços gerados pelas promoções.
5. **Atualização do Cache**: Os dados retornados pela busca online são salvos no cache.
6. **Validação Final**: Unificando cache e online, realiza a verificação definitiva sobre o estoque (Filial vs. Produto), adiciona o Cashback, aplica regras finais de taxas varejo e embalagens para o retorno final.

### Regra do Cache
Os dados obtidos do ERP de forma síncrona representam o estado mais recente de preços, tributos e campanhas. Ao retornar, eles são cacheados (Redis) utilizando a chave composta pelos códigos dos produtos e as características do cliente logado.
O cache tem uma **vida útil de poucos minutos**, permitindo que o e-commerce navegue rapidamente sem onerar o banco de dados do ERP a cada click, mas mantendo a defasagem praticamente nula. Se o parâmetro `atualizarPrecos` for verdadeiro (ou se no fluxo do Carrinho/Checkout), o cache pode ser ignorado forçando uma busca atualizada.

```mermaid
flowchart TD
    A[Início: Obter Preços] --> B[Pesquisa Produtos no Banco Local]
    B --> C[Filtrar ProibidoVenda = true]
    C --> D{Existe no Cache?}
    D -- Sim --> E[Adiciona na Lista de Retorno]
    D -- Não --> F[Buscar no ERP Winthor]
    F --> G[Obter Preço Base e Cesta Básica]
    G --> H[Calcular Taxas Comerciais]
    H --> I[Aplicar Tributações]
    I --> J[Obter e Aplicar Promoções]
    J --> K[Re-Aplicar Tributações nas Promoções]
    K --> L[Gravar no Cache]
    L --> M
    E --> M[Lista Unificada de Preços]
    M --> N[Validação de Estoque por Filial]
    N --> O[Validações Finais: Cashback, Embalagem, Varejo]
    O --> P[Retorno dos Preços]
```

---

## 2. Fluxo de Preços

A busca do preço base é segregada pela presença da Cesta Básica.

- **Com Cesta Básica**: Calculado individualmente considerando os parâmetros de kit/cesta do ERP.
- **Sem Cesta Básica**: Consulta em bloco ao repositório Winthor.

O preço ERP retornado é então modificado por **Taxas Comerciais**, que incluem:
- Percentual de Desconto/Acréscimo do Plano de Pagamento.
- Taxa para Pessoa Física (validando inscrição estadual, se parametrizado).
- Percentual de Desconto Simples Nacional.
- Desconto Cliente (PC Client).

```mermaid
flowchart TD
    A[Buscar Preços Online] --> B{Produto é Cesta Básica?}
    B -- Sim --> C[Calcular Cesta Básica]
    B -- Não --> D[Repositório Preço Winthor]
    C --> E[Lista de Preços ERP]
    D --> E
    E --> F[Validação Inscrição Estadual PF]
    F --> G[Calcular Taxas Comerciais]
    G --> H[Plano Pagamento / Ramo Atividade / Desconto Cliente]
    H --> I[Preço Base Consolidado]
```

---

## 3. Tributação e Impostos

O cálculo de impostos é dinâmico e depende da configuração do Distribuidor (como `CalcularTributacaoComTaxasAplicadas`). Os impostos são obtidos enviando o Preço Base, o Código do Produto, a Filial e a Região do cliente.

### Quais são:
1. **ST (Substituição Tributária)** e **FECP** (Fundo de Combate à Pobreza).
2. **IPI** (Imposto sobre Produtos Industrializados).
3. **Repasse**.
4. **ICMS Partilha**.
5. Redução de **Simples Nacional**.

### Como incidem nos preços:
O cálculo incide criando uma `TributacaoErp` para o produto, cujos valores (ValorSt, ValorIpi, etc.) compõem a `TotalTributacao`.
Na fase final de validação, caso a configuração exija, os tributos são somados diretamente ao `PrecoCliente` juntamente com as taxas comerciais.
Importante: Quando existem promoções que reduzem ou fixam preços (ex: Preço Fixo, Markup), as rotinas `AplicarTributacaoPromocoes` são chamadas para buscar os impostos sobre o novo *preço promocional base*, garantindo consistência fiscal.

```mermaid
flowchart TD
    A[Início: Tributação] --> B{Tributação com Taxas Aplicadas?}
    B -- Sim --> C[Soma Preço Base + Taxas]
    B -- Não --> D[Usa Apenas Preço Base]
    C --> E[Consultar Repositórios de Impostos]
    D --> E
    E --> F[Calcular ST e FECP]
    E --> G[Calcular IPI]
    E --> H[Calcular Repasse]
    E --> I[Calcular ICMS Partilha]
    F --> J[TributacaoErp]
    G --> J
    H --> J
    I --> J
    J --> K[Anexar Total Tributação ao Produto]
```

---

## 4. Campanhas e Promoções

Após ter o preço base e a tributação inicial, o motor busca por promoções aplicáveis ao cliente e à sua região/plano de pagamento.

### Quais são:
- Combo com Preço Fixo
- Promo Mix
- Promo Valor Mínimo
- Faixa de Quantidade
- Markup
- Preços Fixos
- Brindes
- Cashback (Carteira digital e faixas de desconto)
- Pharmalink / Indústrias Isthmus

### Como são obtidas e incidem:
São obtidas através de provedores (ex: `PromocoesDaPlataforma` ou integrações Winthor). 
O agregador `AgregadorListaPromocoes` organiza todas elas. 
- **Descontos Diretos**: Preços fixos, Faixas de Quantidade e Markup substituem ou recalcula o `PrecoBase` da oferta. Posteriormente, a tributação sobre esses novos valores será reconsultada (Fluxo `AplicarTributacaoPromocoes`).
- **Cashback**: Processado na validação final (`AplicarCashBack`), atribuído de acordo com faixas de valores e campanhas vigentes do item.
- **Condições Comerciais e Brindes**: Podem ser condicionados à quantidade do item adicionada no carrinho.

```mermaid
flowchart TD
    A[Obter Promoções] --> B[Carregar Promoções do Cliente]
    B --> C[Consultar Origens: Winthor, Plataforma]
    C --> D[Agrupar: Mix, Combo, Faixa Qtd, Markup, etc]
    D --> E[Filtrar Promoções Bloqueadas]
    E --> F[Aplica Promoção ao Preço do Produto]
    F --> G{A Promoção altera o Preço Base?}
    G -- Sim --> H[AplicarTributacaoPromocoes]
    H --> I[Recalcular Imposto Sobre o Novo Preço]
    G -- Não --> J[Define Oferta/Brinde]
    I --> K[Finaliza Aplicação]
    J --> K
```

---

## 5. Restrições de Vendas

Existem restrições negociais no cadastro do produto que impedem a sua venda ou o simples cálculo de preços na plataforma.

- A regra macro define que produtos com a flag `ProibidoVenda` assinalada como verdadeira são bloqueados precocemente na `PesquisaPrecoProduto`.
- O método `ObterPrecos` ignora essas mercadorias de forma que nenhuma comunicação de preço ou ocupação de cache ocorra para itens não comercializáveis, retornando listas limpas para a interface B2B.

```mermaid
flowchart TD
    A[Requisição de Preços dos Produtos] --> B[Análise da Lista de Pesquisa]
    B --> C{Produto.ProibidoVenda == true?}
    C -- Sim --> D[Remove Produto da Fila de Cálculo]
    C -- Não --> E[Prossegue para Buscar Preço Cache/Online]
```

---

## 6. Validação de Estoque

A verificação de estoque ocorre como a *última linha de defesa* antes do preço ser exibido ou validado no carrinho (dentro de `ValidacaoPrecosWinthor.Validar`). O ERP pode enviar múltiplos preços para o mesmo produto, diferenciados por `CodigoFilial`.

### Regras de Validação:
- Verifica se existe a informação de estoque para a filial de compra.
- Remove da lista os preços vinculados a filiais que possuam **Estoque Disponível == 0**.
- Remove os preços onde o Estoque Disponível é estritamente **menor que a Quantidade Mínima de Compra** configurada no produto.
- Calcula a `Quantidade Solicitada` (usando o fator/múltiplo de embalagem).

```mermaid
flowchart TD
    A[Recebe Preços Consolidados e Cacheados] --> B[Verificar Filial do Preço]
    B --> C[Buscar Estoque por Filial de Compra]
    C --> D{Estoque Existe e > 0?}
    D -- Não --> E[Remover Preço da Lista]
    D -- Sim --> F{Estoque Disponível >= Qtd Mínima Compra?}
    F -- Não --> E
    F -- Sim --> G[Manter Preço Ativo]
    G --> H[Validar Regras de Embalagem e Múltiplos]
    H --> I[Libera Oferta para Exibição]
```
