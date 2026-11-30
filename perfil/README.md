# Eric Oliveira

**Desenvolvedor Full Stack Sênior** · Engenharia de Software e de IA · Rio de Janeiro/RJ

Sistemas que empresas usam de verdade — do caixa da loja ao ERP da franqueadora. Eu especifico, arquiteto e valido; a implementação é feita com agentes de IA sob minha direção, com testes automatizados, revisão independente e publicação em etapas.

[**Portfólio**](https://efsosud-rgb.github.io) · [Currículo](https://efsosud-rgb.github.io/curriculo.html) · [LinkedIn](https://www.linkedin.com/in/eric-oliveira-0602b396) · [efsosud@hotmail.com](mailto:efsosud@hotmail.com)

---

## Em produção

| Projeto | O que é | Stack | Onde |
| --- | --- | --- | --- |
| **Wings System** | ERP/CRM multi-tenant da Wings Company, no ar desde set/2026: CRM de vendas, atendente de IA no WhatsApp, agente de tráfego, studio de mídia e Drive, permissões em sete níveis e auditoria imutável | TypeScript · Node.js · React · PostgreSQL 17 · Docker · Coolify | — |
| **Moleka PDV** | Frente de loja e gestão da sorveteria, em uso no balcão: caixa, estoque por XML da nota, fluxo de caixa e DRE, com instalador Windows testado no CI | Python · FastAPI · SQLite · pywebview · 238 testes | [código](https://github.com/efsosud-rgb/moleka-pdv) |
| **TF Pipas** | ERP da loja de pipas no computador: caixa com cupom térmico e QR Code, produção com lista de materiais, financeiro com DRE e agente de IA local | Laravel 13 · PHP 8.3 · React 19 · FastAPI · Ollama | [código](https://github.com/efsosud-rgb/tf-pipas-system) |
| **Controle de Despesas** | PWA de contas da família, instalável na tela inicial e offline, com os dados só no aparelho | Preact · htm · Service Worker · 47 testes | [app](https://efsosud-rgb.github.io/controle-despesas/) · [código](https://github.com/efsosud-rgb/controle-despesas) |
| **Agente de Tráfego Pago** | Módulo do Wings System: lê Meta e Google todo dia, alerta e propõe ajuste de verba com simulação. Nenhum centavo muda sem aprovação humana registrada | TypeScript · Meta e Google Ads API · 450+ testes | — |

Mais no portfólio: [Mário Gás, Amarjon Biojoias, Lion Eletroposto e a maquete 3D da Still Fit](https://efsosud-rgb.github.io/#projetos).

## Telas

<table>
  <tr>
    <td width="50%" valign="top"><b>Wings System · funil de negociações</b><br>Tela real, com os dados de clientes borrados.<br><br><img src="imagens/wings-system-negociacoes.png" alt="Funil de negociações do Wings System, com dados de clientes borrados"></td>
    <td width="50%" valign="top"><b>Moleka PDV · caixa</b><br>Tela real, em loja de demonstração com dados fictícios.<br><br><img src="https://efsosud-rgb.github.io/imagens/moleka-pdv-caixa.jpg" alt="Caixa do Moleka PDV com uma venda de quatro itens"></td>
  </tr>
  <tr>
    <td valign="top"><b>TF Pipas · frente de caixa</b><br>Tela real, em loja de demonstração com dados fictícios.<br><br><img src="https://efsosud-rgb.github.io/imagens/tf-pipas-pdv.jpg" alt="Frente de caixa do TF Pipas com quatro itens no carrinho"></td>
    <td valign="top"><b>Controle de Despesas</b><br>App público: <a href="https://efsosud-rgb.github.io/controle-despesas/">abrir e instalar</a>.<br><br><img src="https://efsosud-rgb.github.io/imagens/controle-despesas-telas.webp" alt="Telas do app Controle de Despesas"></td>
  </tr>
  <tr>
    <td valign="top"><b>Sofia, a atendente de IA no WhatsApp</b><br>Pré-qualifica o contato e entrega ao vendedor da vez.<br><br><img src="imagens/sofia-sdr-ia.png" alt="Sofia, atendente de IA no WhatsApp"></td>
    <td valign="top"><b>Agente de tráfego pago</b><br>Lê as contas da Meta e do Google; verba só muda com aprovação humana.<br><br><img src="imagens/agente-de-trafego.png" alt="Agente de tráfego pago"></td>
  </tr>
</table>

## Como eu construo

1. **Especificação antes do código.** O que e por quê, critérios de aceite e as decisões de negócio registradas — cada uma com a alternativa descartada.
2. **Revisão independente.** Um agente implementa numa cópia isolada; outro revisa e quebra o código de propósito para ver se os testes pegam. O que mexe com dinheiro, mensagem, permissão ou dado pessoal recebe segunda opinião de outra família de IA.
3. **Produção em etapas.** Staging com cópia do banco, publicação com janela marcada e confirmação minha, auditoria de segurança semanal e backups com restauração testada.

TypeScript · JavaScript · Python · SQL · React · Node.js · FastAPI · PostgreSQL · SQLite · Docker · Coolify · Cloudflare · GitHub Actions · Claude Code · agentes de IA

---

<sub>Tela do Wings System com dados de clientes borrados; as telas de sistema em loja são reais, em ambiente de demonstração com dados fictícios; as demais são reproduções em HTML com dados fictícios.</sub>
