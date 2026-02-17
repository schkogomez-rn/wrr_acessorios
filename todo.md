# WRR Acessórios - Sistema ERP SaaS - TODO

## Fase 1: Infraestrutura e Banco de Dados
- [x] Schema Drizzle completo (usuários, lojas, produtos, estoque, transferências, vendas, equipes)
- [x] Migrations SQL aplicadas
- [x] Índices de performance para queries críticas

## Fase 2: Autenticação e Hierarquia de Usuários
- [x] Sistema de autenticação com OAuth Manus
- [x] Hierarquia de 7 níveis (Admin, Gerente Geral, Gerente Loja, Supervisor Estoque, Vendedor, Estoquista, Parceiro)
- [x] Permissões granulares por função
- [x] Proteção de rotas e procedures
- [x] Testes de autenticação

## Fase 3: Gestão de Produtos
- [x] Cadastro completo de produtos (código, barras, descrição, categoria, preço, especificações)
- [x] 6 categorias principais (Construção, Limpeza, Papelaria, Embalagens, Utilidades, Automotivo)
- [x] Upload de múltiplas fotos de produtos
- [ ] Importação em lote via Excel/CSV
- [x] Busca e filtros avançados
- [x] Histórico de alterações de preço

## Fase 4: Controle de Estoque Multi-Loja
- [x] Estrutura de lojas (Matriz, Filiais, Parceiros)
- [x] Visão unificada de estoque
- [x] Estoque por localização
- [x] Alertas inteligentes (crítico, baixo, parado, excesso)
- [x] Reservas automáticas
- [ ] Previsão de esgotamento
- [x] Histórico de movimentações

## Fase 5: Sistema de Transferências Entre Lojas
- [x] Fluxo completo (solicitação, aprovação, separação, expedição, recebimento, finalização)
- [x] Rastreamento em tempo real
- [ ] Geração de romaneio
- [ ] Notificações automáticas
- [x] Histórico de transferências

## Fase 6: PDV (Ponto de Venda)
- [x] Busca de produtos (código de barras/nome)
- [ ] Carrinho de compras
- [ ] Seleção de cliente
- [x] Múltiplas formas de pagamento (Dinheiro, Débito, Crédito, PIX)
- [ ] Cálculo de desconto
- [ ] Emissão de cupom/nota fiscal
- [x] Histórico de vendas

## Fase 7: Dashboard Gerencial
- [x] Métricas principais (vendas, estoque, alertas)
- [ ] Gráficos interativos (vendas por período, produtos mais vendidos, estoque por loja)
- [x] Visão consolidada multi-loja
- [ ] Filtros por período e loja
- [ ] Indicadores de desempenho

## Fase 8: Gestão de Equipes
- [x] Cadastro de usuários com foto
- [x] Vinculação a lojas
- [x] Controle de metas de vendas
- [x] Sistema de comissões
- [ ] Dashboard de desempenho individual
- [ ] Dashboard de desempenho por equipe

## Fase 9: Relatórios Gerenciais
- [ ] Curva ABC de produtos
- [ ] Análise de vendas por período/loja/vendedor
- [ ] Relatório de movimentações de estoque
- [ ] Relatório de inventário
- [ ] Exportação em PDF/Excel

## Fase 10: Movimentações de Estoque
- [x] Entradas (compra, transferência recebida, devolução cliente, ajuste positivo)
- [x] Saídas (venda, transferência enviada, devolução fornecedor, perda/quebra, ajuste negativo)
- [x] Rastreamento completo
- [x] Auditoria de movimentações

## Fase 11: Interface Premium WRR
- [x] Splash screen animada com logo 3D
- [x] Tema escuro industrial
- [x] Gradientes metálicos prata/cromado
- [x] Paleta de cores WRR (#c0c5ce, #3b82f6, #1a1a1a)
- [x] Componentes customizados
- [x] Responsividade completa

## Fase 12: Testes e Validação
- [x] Testes unitários (vitest)
- [x] Testes de fluxos críticos
- [x] Validação de permissões
- [ ] Performance e otimização
- [x] Checkpoint final

## Fase 13: Entrega
- [ ] Documentação de uso
- [ ] Guia de configuração
- [ ] Suporte inicial
