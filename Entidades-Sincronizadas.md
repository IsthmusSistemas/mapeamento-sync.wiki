# Entidades Sincronizadas

Levantamento das 43 entidades do `TipoSincronizacaoEnum`, com os campos de cada DTO de carga e o tamanho máximo (MaxLength) configurado no EF Core quando aplicável. Campos string sem MaxLength explícito usam `nvarchar(max)` (sem limite) por padrão do EF.

---

## 1. Produto (`ProdutoLoad`)
Produto do catálogo comercializado pela distribuidora: identificação, classificação (departamento/categoria/seção), dimensões, tributação e regras de venda.

- Codigo: long
- Nome: string (maxlength: 300)
- Descricao: string
- Resumo: string
- CodigoDepartamento: long
- CodigoCategoria: long
- CodigoSubcategoria: long
- CodigoSecao: long
- CodigoBarras: string (maxlength: 20)
- CodigoBarrasTributacao: string
- CodigoMarca: long
- NCM: string
- Peso: decimal
- Altura: decimal
- Largura: decimal
- Comprimento: decimal
- Multiplo: decimal
- Unidade: string
- CodigoFabrica: string
- CodigoFornecedor: long
- NumeroOriginal: string
- DistribuidoraId: long
- DataAtualizacao: DateTime
- CodigoDepartamentoSite: string
- CodigoCategoriaSite: string
- CodigoSubCategoriaSite: string
- NomeDepartamentoSite: string
- NomeCategoriaSite: string
- NomeSubCategoriaSite: string
- Natureza: string
- GrupoFaturamento: string
- ForaLinha: bool
- ProibidoVenda: bool
- DataPrimeiraCompra: DateTime?
- Ativo: bool
- CodigoLinhaPrazo: long
- CodigoProdutoPrincipal: long
- UsaPrecoFixo: bool
- NomeDepartamento: string
- NomeSecao: string
- NomeCategoria: string
- NomeSubcategoria: string
- Tags: string
- CodigosProdutosSimulares: string
- CodigoFilialRetira: string
- EmbalagemMaster: string
- ImportadoDeOutroPais: string
- CodigoLinha: long
- QuantidadeUnidadeCaixa: decimal
- PesoVariavel: bool
- QuantidadeUnidadeCaixaVenda: decimal
- CestaBasica: bool
- RestricaoTransporte: TipoRestricaoTransporte (enum)
- QuantidadeMinimaCompra: decimal
- DescricaoEmbalagemProduto: string?
- ForaLinhaFiliaisJson: string
- CodigoLocalPadrao: long?

---

## 2. Cliente (`ClienteLoad`)
Cliente (comprador) cadastrado na distribuidora: dados cadastrais, fiscais, de crédito, endereço e permissões de acesso ao B2B.

- Codigo: long
- Nome: string
- PessoaJuridica: bool
- NumeroDocumento: string (maxlength: 20)
- CodigoClientePrincipal: long
- ConsumidorFinal: bool
- ValidarMultiploVenda: bool
- RazaoSocial: string
- Ativo: bool
- DistribuidoraId: long
- CodigoRamoAtividade: long
- CodigoCobranca: string
- CodigoPraca: long
- CodigoRede: long
- Email: string
- CodigoFilialNf: string
- LimiteCredito: decimal
- PercentualCliente: decimal
- SimplesNacional: bool
- ClasseVenda: string
- UsarPlanosMedicamento: bool
- GerarTitulosSt: bool
- Bloqueado: bool
- BloqueadoSefaz: bool
- Cep: string
- Uf: string
- Inadimplente: bool
- PermiteAlterarPlanoPagamento: bool
- Endereco: string
- Cidade: string
- Bairro: string
- Telefone: string
- NumeroEndereco: string
- ComplementoEndereco: string
- CodigoFornecedorFrete: long
- PodeAcessarB2B: bool
- PodeAcessarApp: bool
- InscricaoEstadual: string
- CodigoBairro: long
- CodigoCidade: long
- CodigoCidadeComercial: long
- CalculaRepasse: bool
- PermiteVendaSemEstoque: bool
- PermiteCondicaoVenda1: bool
- PermiteCondicaoVenda9: bool

---

## 3. Organizacao (`OrganizacaoMenuTotalLoad` → lista de `OrganizacaoMenuLoad`)
Árvore de departamento/categoria/subcategoria usada para montar o menu de navegação do catálogo. **Armazenamento tipo documento (Storage)** — não é tabela SQL relacional, sem MaxLength de EF aplicável.

Wrapper:
- Organizacoes: List\<OrganizacaoMenuLoad\>

Campos de cada item (`OrganizacaoMenuLoad`):
- DistribuidoraId: long
- NivelDepartamento: TipoNivelOrganizacao (enum)
- NivelCategoria: TipoNivelOrganizacao (enum)
- NivelSubCategoria: TipoNivelOrganizacao (enum)
- CodigoDepartamento: long
- CodigoCategoria: long
- CodigoSubCategoria: long
- NomeDepartamento: string
- NomeCategoria: string
- NomeSubCategoria: string
- CodigoDepartamentoSite: string
- CodigoCategoriaSite: string
- CodigoSubCategoriaSite: string

---

## 4. Marca (`MarcaLoad`)
Marca comercial associada a produtos.

- Codigo: long
- Nome: string (maxlength: 100)
- DistribuidoraId: long
- Ativo: bool

---

## 5. Estoque (`EstoqueLoad`)
Saldo de estoque disponível de um produto por filial/local.

- CodigoProduto: long
- EstoqueDisponivel: decimal
- DistribuidoraId: long
- CodigoFilial: string
- CodigoFilialRetira: string

---

## 6. Filial (`FilialLoad`)
Unidade/filial da distribuidora onde estoque e pedidos são operados.

- Codigo: string
- Uf: string
- Cnpj: string
- RazaoSocial: string
- FilialVirtual: string
- NomeExibicao: string
- DistribuidoraId: long
- Cep: string (maxlength: 10)
- Cidade: string

---

## 7. Vendedor (`VendedorLoad`)
Representante comercial (RCA) vinculado a clientes e vendas — primeiro nível da hierarquia Vendedor → Supervisor → Gerente.

- Codigo: long
- Nome: string
- Email: string
- Ativo: bool
- Cpf: string
- DistribuidoraId: long
- CodigoSupervisor: long
- AreaAtuacao: string
- CodigoFilial: string
- Telefone: string
- UsaRcaOperador: bool
- PermiteVendaSemEstoque: bool

---

## 8. RestricaoVenda (`RestricaoVendaLoad`)
Regra que restringe a venda de produtos/planos para combinações de cliente, produto, vendedor, filial, praça, etc.

- Codigo: long
- CodigoCobranca: string
- CodigoSecao: long
- TipoPessoa: string
- CondicaoVenda: long
- CodigoMarca: long
- CodigoPraca: long
- CodigoBarras: string
- ClasseProduto: string
- CodigoFilial: string
- CodigoDepartamento: long
- CodigoRegiao: long
- ValorMinimoVenda: decimal
- CodigoVendedor: long
- CodigoCliente: long
- CodigoFornecedor: long
- CodigoRamoAtividade: long
- CodigoSupervisor: long
- CodigoPlanoPagamento: long
- CodigoProduto: long
- DistribuidoraId: long

---

## 9. LinhaPrazo (`LinhaPrazoLoad`)
Linha de prazo — agrupador de condições de pagamento associável a um produto (filtra os planos de pagamento exibidos no carrinho).

- Codigo: long
- Descricao: string
- Obrigatorio: bool
- DistribuidoraId: long

---

## 10. Embalagem (`EmbalagemLoad`)
Unidade/fator de embalagem de venda de um produto por filial.

- CodigoProduto: long
- Unidade: string
- Descricao: string
- CodigoFilial: string
- FatorPreco: decimal
- QuantidadeUnitaria: decimal
- CodigoBarras: string
- TipoEmbalagem: TipoEmbalagemEnum (enum)
- DistribuidoraId: long
- DeveValidar: bool

---

## 11. PesquisaProdutos
**Sem loader/DTO implementado dentro de LoaderMonolito.** O valor 11 do enum existe, mas não há classe `PesquisaProdutosLoad` nem `LoaderService` associado neste módulo. A pesquisa de produtos é tratada por projetos irmãos (`PesquisaProdutos`, `ExtractorMonolito`), fora do escopo deste levantamento.

---

## 12. ClientePlanosPagamento (`ClientePlanoPagamentoLoad`)
Vínculo entre cliente e plano(s) de pagamento permitido(s).

- CodigoPlanoPagamento: long
- CodigoCliente: long
- TipoPlanoPagamento: TipoPlanoPagamento (enum)
- DistribuidoraId: long

---

## 13. ClienteRegioes (`ClienteRegiaoLoad`)
Vínculo entre cliente e região de atendimento, por filial.

- CodigoCliente: long
- CodigoRegiao: long
- DistribuidoraId: long
- CodigoFilial: string

---

## 14. ClienteVendedores (`ClienteVendedorLoad`)
Vínculo entre cliente e vendedor(es) responsáveis pelo atendimento.

- CodigoCliente: long
- CodigoVendedor: long
- DistribuidoraId: long
- TipoVendedor: TipoVendedor (enum)
- CodigoVendedorExterno: long

---

## 15. Cobranca (`CobrancaLoad`)
Forma/condição de cobrança do cliente (boleto, cartão de crédito).

- Boleto: bool
- Codigo: string
- Nome: string
- CartaoCredito: bool
- PrazoMaximoVenda: int
- DistribuidoraId: long

---

## 16. Gerente (`GerenteLoad`)
Gerente comercial — nível hierárquico acima de supervisor no módulo RCA.

- Codigo: long
- Nome: string
- Email: string
- Cpf: string
- DistribuidoraId: long

---

## 17. DetalhesProduto (`DetalhesProdutoLoad`)
Informações adicionais agrupadas de um produto. **Armazenamento tipo documento (Storage)** — não é tabela SQL relacional, sem MaxLength de EF aplicável.

- CodigoProduto: long
- DistribuidoraId: long
- AgrupamentoInformacoes: List\<AgrupamentoInformacoesAdicionais\>

---

## 18. LinhaPrazoCliente (`LinhaPrazoClienteLoad`)
Vínculo entre cliente, linha de prazo e plano de pagamento padrão.

- CodigoLinhaPrazo: long
- CodigoCliente: long
- CodigoPlanoPagamento: long
- Padrao: bool

---

## 19. PlanoPagamento (`PlanoPagamentoLoad`)
Plano/condição de pagamento: prazo, número de parcelas, percentual, formas de cobrança aceitas.

- Codigo: long
- Descricao: string
- Ativo: bool
- Percentual: decimal
- ValorMinimoVenda: decimal
- ValorMinimoParcela: decimal
- PermiteBoleto: bool
- IndicePreco: long
- NumeroDias: int
- NumeroParcelas: int
- CampoIntegracao: bool
- FormaParcelamento: FormaParcelamento (enum)
- DistribuidoraId: long
- Prazos: List\<int\>
- CodigosCobranca: List\<string\>
- CodigoFilial: string
- GrupoFaturamento: string
- CampoIntegracaoVendaAssistida: bool?

---

## 20. Praca (`PracaLoad`)
Praça comercial — agrupa clientes por área de atuação de uma filial.

- Codigo: long
- CodigoRegiao: long
- NomePraca: string
- CodigoFilial: string
- DistribuidoraId: long

---

## 21. ProdutoMultiplo (`ProdutoMultiploLoad`)
Múltiplo de venda de um produto, específico por filial.

- CodigoFilial: string
- Multiplo: decimal
- CodigoProduto: long
- DistribuidoraId: long

---

## 22. RamoAtividade (`RamoAtividadeLoad`)
Ramo de atividade econômica do cliente.

- Codigo: long
- Nome: string
- DistribuidoraId: long
- Percentual: decimal

---

## 23. Rede (`RedeLoad`)
Rede/grupo comercial de clientes (permite login entre clientes da mesma rede).

- Codigo: long
- Nome: string
- DistribuidoraId: long

---

## 24. Regiao (`RegiaoLoad`)
Região de atendimento vinculada a uma praça/filial.

- Nome: string
- Codigo: long
- DistribuidoraId: long
- CodigoFilial: string
- Ativo: bool

---

## 25. Supervisor (`SupervisorLoad`)
Supervisor comercial — nível hierárquico entre vendedor e gerente no módulo RCA.

- Codigo: long
- Nome: string
- Ativo: bool
- Cpf: string
- DistribuidoraId: long
- CodigoGerente: long
- Email: string

---

## 26. AlvaraProduto (`AlvaraProdutoGrupoLoad` → lista de `AlvaraProdutoLoad`)
Alvará/documentação exigida para a venda de um produto (ex.: produtos controlados).

Wrapper:
- CodigoProduto: long
- Alvaras: List\<AlvaraProdutoLoad\>

Campos de cada item (`AlvaraProdutoLoad`):
- CodigoProduto: long
- CodigoAlvara: int
- Descricao: string (maxlength: 100)
- CriticaNumeroDocumento: bool
- CriticaValidade: bool
- Obrigatorio: bool
- Tipo: TipoAlvaraEnum (enum)

---

## 27. VendedorFornecedores (`VendedorFornecedorLoad`)
Vínculo entre vendedor e fornecedores que ele atende.

- CodigoVendedor: long
- CodigoFornecedor: long

---

## 28. VendedorDepartamentoSecao (`VendedorDepartamentoSecaoLoad`)
Vínculo entre vendedor e departamento/seção de produtos que ele atende.

- CodigoVendedor: long
- CodigoDepartamento: long
- CodigoSecao: long

---

## 29. PlanoPagamentoRestricao (`PlanoPagamentoRestricaoLoad`)
Restrição aplicada a um plano de pagamento.

- DistribuidoraId: long
- CodigoPlanoPagamento: long
- TipoRestricaoPlanoPagamento: TipoRestricaoPlanoPagamentoEnum (enum)
- Valor: long

---

## 30. Cidade (`CidadeLoad`)
Cidade cadastrada (com código IBGE), usada em endereços de cliente.

- Codigo: int
- Nome: string (maxlength: 100)
- CodigoIBGE: int
- UF: string

---

## 31. SACAssunto (`SacAssuntoLoad`)
Assunto principal de um chamado de SAC.

- Codigo: long
- Descricao: string (maxlength: 100)
- Ativo: bool
- LiberadoSite: bool

---

## 32. SACMotivo (`SacMotivoLoad`)
Motivo (subcategoria vinculada a um assunto) de um chamado SAC, com SLA nominal em dias.

- CodigoIntegracao: string (maxlength: 30)
- Descricao: string (maxlength: 100)
- ValorIntegracao: string (maxlength: 30)
- Ativo: bool

---

## 33. Fornecedor (`FornecedorLoad`)
Fornecedor de produtos da distribuidora.

- Codigo: long
- Nome: string
- NomeFantasia: string

---

## 34. SACNivel (`SacNivelLoad`)
Nível de atendimento/escalonamento de um chamado SAC.

- CodigoIntegracao: string (maxlength: 30)
- Descricao: string (maxlength: 100)
- ValorIntegracao: string (maxlength: 30)
- Ativo: bool

---

## 35. Transportadora (`TransportadoraLoad`)
Transportadora usada na logística de entrega.

- Codigo: long
- Nome: string
- Email: string
- Ativo: bool

---

## 36. SACChamado (`SacChamadoLoad`)
Chamado de atendimento (SAC) aberto por um cliente.

- CodigoIntegracao: long
- CodigoCliente: long
- NomeContato: string (maxlength: 150)
- StatusErp: string
- DataAbertura: DateTime
- Descricao: string (maxlength: 1000)
- Observacao: string (maxlength: 500)
- CodigoAssunto: long
- CodigoVendedor: long
- NumeroNotaFiscal: string (maxlength: 30)
- CodigoTransportador: long
- Telefone: string (maxlength: 20)
- DataFechamento: DateTime?
- NumeroPedido: long

---

## 37. SACItemChamado (`SacItemChamadoLoad`)
Item de produto vinculado a um chamado SAC (quantidade faturada/reclamada).

- CodigoProduto: long
- CodigoIntegracao: long
- QuantidadeFaturada: decimal
- QuantidadeReclamada: decimal
- Descricao: string (maxlength: 200)
- PrecoCompra: decimal

---

## 38. CestaBasica (`CestaBasicaLoad`)
Vínculo de um produto à cesta básica, com quantidade por filial.

- Codigo: long
- CodigoProduto: long
- Quantidade: decimal
- CodigoFilial: string

---

## 39. ClienteFilial (`ClienteFilialLoad`)
Vínculo entre cliente e filial (cobrança/vendedor associados).

- CodigoCliente: long
- CodigoFilial: string
- CodigoCobranca: string
- CodigoVendedor: long

---

## 40. RepresentanteCliente (`RepresentanteClienteLoad`)
Vínculo entre cliente e representante (RCA).

- ClienteId: long
- RepresentanteId: long
- PerfilRepresentante: int
- PodeEnviarPedidoCliente: bool

---

## 41. FilialRetiraFornecedor (`FilialRetiraFornecedorLoad`)
Regra que define de qual filial o estoque deve ser retirado, cruzando filial de compra, fornecedor e UF do cliente.

- CodigoFilial: string
- CodigoFornecedor: long
- UfCliente: string
- CodigoFilialRetira: string
- DistribuidoraId: long

---

## 42. ProdutoSubSelectForaLinha (`ProdutoLoad`)
Subconjunto de produtos fora de linha usado em fluxo de seleção alternativa. Usa o **mesmo DTO e os mesmos campos de Produto** (item 1), com binding de repositório/transformer próprio.

---

## 43. ClienteEndereco (`ClienteEnderecoLoad`)
Endereço de entrega cadastrado do cliente.

- CodigoCliente: long
- CodigoCidade: long
- DataCadastro: DateTime
- DataAlteracao: DateTime?
- CodigoIntegracao: long
- CEP: string (maxlength: 9)
- Endereco: string (maxlength: 200)
- Numero: string (maxlength: 20)
- Bairro: string (maxlength: 80)
- Complemento: string

---

## Notas

- Campos string sem "(maxlength: N)" indicado não têm `HasMaxLength` explícito no EF Core — usam `nvarchar(max)` (sem limite) por padrão.
- `Organizacao` e `DetalhesProduto` são entidades de **Storage**, sem tabela SQL/EF associada — não têm MaxLength de banco.
- `PesquisaProdutos` (11) não tem implementação em LoaderMonolito.
