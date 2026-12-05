# Requisitos — Gestão que Transforma

**Atores:** *empreendedor* (pequeno comerciante que pede ajuda) e *profissional* (especialista de Administração que orienta).

## Requisitos funcionais

| Código | Requisito | Tela do protótipo |
|---|---|---|
| RF01 | Cadastrar conta (nome, negócio, e-mail e senha) | Cadastro |
| RF02 | Entrar com e-mail e senha | Login |
| RF03 | Enviar um desafio informando negócio, área de apoio e descrição | Conte seu desafio |
| RF04 | Validar os campos obrigatórios e confirmar o envio | Conte seu desafio / Desafio enviado |
| RF05 | Navegar pelas áreas de apoio (Finanças, Marketing, Pessoas, Estratégia, Operações, Atendimento) | Início |
| RF06 | Listar profissionais e filtrar por área | Profissionais |
| RF07 | Exibir o perfil do profissional (especialidade, nota, sobre) | Perfil do profissional |
| RF08 | Conversar com o profissional por mensagens | Conversa |
| RF09 | Listar materiais e filtrar por tipo (e-book, curso, vídeo, artigo) | Orientações e materiais |
| RF10 | Acompanhar os desafios enviados e sua situação (em análise, em andamento, concluído) | Meus desafios |

## Requisitos não funcionais

| Código | Requisito |
|---|---|
| RNF01 | **Usabilidade:** linguagem simples, poucos passos por tela e botões grandes, para quem tem pouca familiaridade com tecnologia |
| RNF02 | **Responsividade:** funcionar em celular e em computador |
| RNF03 | **Compatibilidade:** abrir nos principais navegadores, sem instalação |
| RNF04 | **Segurança e privacidade:** cada empreendedor vê apenas os próprios desafios e conversas, e a senha não é exibida |
| RNF05 | **Desempenho:** cada tela abre em menos de 2 segundos em conexão móvel comum |
| RNF06 | **Acessibilidade:** campos com rótulo e contraste adequado entre texto e fundo |

## Funcionalidades principais
1. Cadastro e login.
2. Conte seu desafio (formulário curto).
3. Escolha de profissional por área e perfil.
4. Conversa com o profissional.
5. Materiais de apoio.
6. Acompanhamento dos desafios.

## Regras de negócio
- Todo desafio nasce de **um problema que pede solução.**.
- Um desafio pertence a uma área e, depois da triagem, a no máximo um profissional.
- As mensagens pertencem a um desafio.
