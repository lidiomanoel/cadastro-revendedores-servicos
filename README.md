# Cadastro de revendedores (serviço)

**Ver online:** https://lidiomanoel.github.io/cadastro-revendedores-servicos/

Protótipo de **cadastro de revendedores de serviços com aprovação manual**, feito pela LIDMAY TECH para a reunião de entendimento do negócio. O serviço do cliente ainda não foi definido, então os campos são genéricos.

Versão irmã: [cadastro-revendedores-produtos](https://github.com/lidiomanoel/cadastro-revendedores-produtos).

## Telas

O protótipo começa numa **tela de entrada com login simulado** (sem senha), em que você escolhe o perfil:

| Perfil | Telas | O que faz |
|---|---|---|
| **Revendedor (visitante)** | Cadastro | Formulário em 5 passos: empresa, contato, atuação e capacidade, documentos e revisão. Ao enviar, entra logado como esse revendedor. |
| **Revendedor** | Meu cadastro | Status da aprovação, motivo da pendência ou da reprovação, reenvio de documentos e dados enviados. |
| | Vender serviço | **Bloqueado até a aprovação.** Depois de aprovado: catálogo de serviços com valor ao cliente final e comissão do revendedor. Ele escolhe os serviços, informa os dados do cliente final e abre a ordem de serviço. |
| | Minhas ordens | Ordens abertas, comissão a receber e comissão liberada, e o andamento de cada ordem. |
| **Aprovador** | Solicitações | Lista com filtros, checklist de análise, documentos, histórico e as ações de aprovar, pedir ajuste e reprovar. |
| | Ordens de serviço | Ordens de todos os revendedores, com os dados do cliente final. Agenda (data e técnico), inicia, conclui (libera a comissão) ou cancela com motivo. |

Use o botão **Trocar perfil**, no topo, para alternar entre revendedor e aprovador durante a demonstração.

### Roteiro de demonstração
1. Entre como **revendedor** → **Fazer novo cadastro** → **Preencher com exemplo** → envie.
2. Veja o status *Aguardando análise* e a tela "Vender serviço" bloqueada.
3. **Trocar perfil** → **Aprovador** → abra a solicitação → *Iniciar análise* → *Aprovar*.
4. **Trocar perfil** → entre com a conta recém-aprovada → escolha serviços, preencha o cliente final e abra a ordem.
5. **Trocar perfil** → **Aprovador** → **Ordens de serviço** → agende, execute e conclua. A comissão aparece como liberada para o revendedor.

### Fluxos de status
- Cadastro: `Aguardando análise` → `Em análise` → `Aprovado` ou `Reprovado` (com `Pendência` possível durante a análise).
- Ordem de serviço: `Aberta` → `Agendada` → `Em execução` → `Concluída` (ou `Cancelada`). A comissão é liberada na conclusão.

## Como abrir

Abra o `index.html` no navegador. Não precisa de servidor nem de instalação.

- Os dados são **de exemplo** e ficam salvos só no navegador (`localStorage`). O botão **Restaurar dados de exemplo**, nas telas do aprovador, volta tudo ao estado inicial.
- O botão **Preencher com exemplo** no primeiro passo agiliza a demonstração.
- Login, pagamentos, e-mails e notificações são **simulados**: aparecem no histórico, mas nada é cobrado nem enviado.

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
- Quem define o preço ao cliente final: o fornecedor (tabela fixa) ou o revendedor?
- Como e quando a comissão é paga (mensal, por ordem concluída, após o pagamento do cliente)?
- Quem cobra o cliente final: o fornecedor ou o revendedor?
- Quem agenda com o cliente: a equipe do fornecedor ou o próprio revendedor?
- O revendedor que também executa (credenciado) recebe a ordem para ele mesmo executar?
