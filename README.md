
Este é um mini projeto que visa auxiliar de MEIs a pequenos empresários na gestão de seus negócios através de uma tutoria especializada, aproximando o empresário ao tutor .

# Gestão que Transforma

Aplicativo que conecta pequenos comerciantes a profissionais de Administração, para que consigam orientação prática sobre os desafios do dia a dia do negócio.

> Projeto Integrador — Trabalho Final: proposta de sistema, documentação e protótipo navegável (sem implementação em código de produção).

## Protótipo navegável

- **Protótipo (HTML interativo):** : https://chrissousa002.github.io/Gestao-que-transforma/



O protótipo está em [`index.html`](index[1].html), com 11 telas. O menu à esquerda lista todas e leva direto a qualquer uma; os botões do próprio app também navegam entre elas. Os dados são simulados e não ficam salvos.

## 1. Problema

Pequenos comerciantes do bairro Dirceu tocam o negócio sozinhos e travam em decisões de gestão: o dinheiro da loja se mistura com o pessoal, falta controle de estoque, a divulgação é improvisada e o atendimento não fideliza clientes. Contratar consultoria é caro e eles não sabem a quem pedir ajuda.

## 2. Justificativa

Pequenos negócios dependem de gestão básica para sobreviver, mas raramente têm acesso a orientação especializada. Existem profissionais de Administração dispostos a ajudar, mas falta um canal simples que ligue as duas pontas. O aplicativo cria esse canal com linguagem acessível, formulário curto e conversa direta.

## 3. Público-alvo

- **Principal:** pequenos comerciantes e microempreendedores do Dirceu (padarias, lanchonetes, lojas de bairro), muitas vezes com pouca familiaridade com tecnologia.
- **Secundário:** profissionais de Administração que prestam a orientação.

## 4. Objetivos

 facilitar o acesso de pequenos comerciantes a orientação de gestão personalizada.

**Específicos:**
1. Permitir que o comerciante descreva seu desafio em um formulário curto.
2. Organizar os desafios por área (Finanças, Marketing, Pessoas, Estratégia, Operações, Atendimento).
3. Apresentar profissionais por área e permitir conversar com eles.
4. Disponibilizar materiais práticos de apoio.
5. Permitir acompanhar a situação de cada desafio.

## 5. Solução proposta e escopo

**Dentro do escopo:** cadastro e login; formulário de desafio; lista e perfil de profissionais; conversa; materiais; acompanhamento de desafios.

**Fora do escopo:** pagamentos, videochamada, envio de arquivos, notificações, avaliações, painel administrativo e publicação nas lojas de aplicativos.

## 6. Documentação

| Item | Arquivo |
|---|---|
| Requisitos funcionais, não funcionais e funcionalidades | [`requisitos.md`](requisitos[1].md) |
| Diagrama Entidade-Relacionamento | [`modelo-dados.png`](modelo-dados[1].png) / [`modelo-dados.pdf`](modelo-dados[1].pdf) |
| Wireframes das telas | [`wireframes/`](wireframes/) |
| Protótipo navegável | [`index.html`](index[1].html) |

## 7. Fluxo de navegação

Boas-vindas → Login ou Cadastro → **Início** → Conte seu desafio → Desafio enviado → **Meus desafios**.
Do Início também se vai para **Profissionais** → Perfil do profissional → **Conversa**, e para **Orientações e materiais**. A barra inferior alterna entre Início, Meus desafios, Profissionais e Materiais.
