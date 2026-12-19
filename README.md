# Cadastro de revendedores (serviço)

**Ver online:** https://lidiomanoel.github.io/cadastro-revendedores-servicos/

Protótipo de **cadastro de revendedores de serviços com aprovação manual**, feito pela LIDMAY TECH para a reunião de entendimento do negócio. O serviço do cliente ainda não foi definido, então os campos são genéricos.

Versão irmã: [cadastro-revendedores-produtos](https://github.com/lidiomanoel/cadastro-revendedores-produtos).

## Telas

| Tela | Para quem | O que faz |
|---|---|---|
| **Cadastro** (`#cadastro`) | Revendedor / parceiro | Formulário em 5 passos: empresa, contato, atuação e capacidade, documentos e revisão. Gera um número de protocolo. |
| **Acompanhar** (`#acompanhar`) | Revendedor / parceiro | Consulta pelo protocolo ou CNPJ. Mostra o status e o motivo da pendência ou da reprovação, e permite reenviar documentos. |
| **Painel de aprovação** (`#painel`) | Equipe interna | Lista com filtros por status, busca, detalhe de cada solicitação, checklist de análise, documentos, histórico e as ações de aprovar, pedir ajuste e reprovar. |

### Fluxo de status

`Aguardando análise` → `Em análise` → `Aprovado` ou `Reprovado`

A partir de *Em análise*, a equipe pode pedir ajuste (`Pendência`). O revendedor reenvia os documentos e o cadastro volta para *Em análise*. Aprovar gera um código de revendedor.

## Como abrir

Abra o `index.html` no navegador. Não precisa de servidor nem de instalação.

- Os dados são **de exemplo** e ficam salvos só no navegador (`localStorage`). O botão **Restaurar dados de exemplo** no painel volta tudo ao estado inicial.
- O botão **Preencher com exemplo** no primeiro passo agiliza a demonstração.
- E-mails e notificações são **simulados**: aparecem no histórico, mas nada é enviado.

## Estrutura

Tudo fica num único `index.html` (HTML, CSS e JS puros). O que muda entre a versão de produto e a de serviço está no bloco `CONFIG` no topo do script: campos específicos, documentos, checklist, textos e dados de exemplo.

Identidade visual: LIDMAY TECH (Azul profundo `#0B1026`, Azul elétrico `#0EA5FF`, Roxo Tech `#8B5CF6`, Montserrat).

## O que é específico de serviço

- **Atuação e capacidade:** modelo de atuação (vender/indicar com comissão, executar como credenciado, ou ambos), especialidades, cidades atendidas, raio de atendimento, tamanho da equipe, experiência, seguro de responsabilidade civil, certificações e portfólio.
- **Documentos:** contrato social/CCMEI, cartão CNPJ, comprovante de endereço, certificados técnicos e certidões negativas.
- **Checklist de análise:** CNAE compatível, certificações conferidas, referências verificadas, demanda na região e certidões em dia.

## Roteiro de perguntas para a reunião

### Negócio
- O que exatamente é revendido? Existe catálogo, tabela de preços, margem ou comissão definida?
- Quem pode ser revendedor: só CNPJ, ou também pessoa física / MEI?
- Existe exclusividade de região? Um revendedor bloqueia outros na mesma área?
- Há níveis de revendedor (ex.: bronze, prata, ouro) ou requisitos mínimos (volume, faturamento)?

### Aprovação
- Quem aprova? Uma pessoa, uma equipe, mais de um nível?
- Quais critérios usam hoje para aprovar ou reprovar? O checklist do protótipo bate com a realidade?
- Qual o prazo de resposta prometido ao revendedor?
- Reprovado pode tentar de novo? Depois de quanto tempo?
- Precisa consultar CNPJ na Receita / Serasa automaticamente?

### Depois da aprovação
- O que o revendedor recebe: acesso a um portal, catálogo, contrato para assinar?
- Precisa de contrato com assinatura digital?
- Integra com algum sistema (ERP, CRM, e-commerce, planilha)?

### Comunicação e dados
- Notificações por e-mail, WhatsApp ou ambos?
- Quais documentos são realmente obrigatórios?
- Quem acessa o painel? Precisa de login com perfis diferentes?
- Volume esperado de cadastros por mês?

### Específico de serviço
- O revendedor só **vende/indica** o serviço, ou também **executa**? Ou os dois modelos coexistem?
- Como é a remuneração: comissão sobre venda, repasse por serviço executado, valor fixo?
- Quais certificações ou registros são obrigatórios (NR-10, NR-35, CREA...)?
- Quem responde pela qualidade do serviço? Há SLA, garantia ou avaliação do cliente final?
- Precisa de seguro de responsabilidade civil?
- Como as ordens de serviço chegam ao parceiro depois de aprovado?
