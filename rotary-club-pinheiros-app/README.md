# Rotary Club Pinheiros — Protótipo do App (Piloto)

Protótipo navegável, mobile-first, para apresentação à diretoria antes de iniciar a
construção do aplicativo real. **Não tem backend** — é um único arquivo HTML/CSS/JS
autocontido, com dados fictícios, pensado para validar estrutura e navegação
rapidamente.

## Como abrir

Basta abrir `index.html` em qualquer navegador (inclusive no celular). Não precisa de
instalação, servidor ou build.

## O que o piloto demonstra

- **Timeline pública do clube** (`#/timeline`) — acessível por link, sem login,
  como um mural de comunicados, notícias e eventos do clube.
- **Login de demonstração** (`#/login`) — em vez de senha real, escolha qual perfil
  simular. Cada um enxerga uma versão diferente da área do associado:
  - **Associado(a)** — vê e edita os próprios dados cadastrais e o próprio
    financeiro (mensalidades e jantares semanais). Não publica na timeline
    nem acessa o perfil de outros associados.
  - **Presidente, Secretário(a), Tesoureiro(a) e Diretor(a) de Protocolo** —
    tudo do associado, mais: publicar comunicados/eventos na timeline pública
    e abrir o perfil de qualquer associado (dados cadastrais + situação
    financeira) para consulta.
  - **Secretário(a)** é o único perfil que, além de consultar, também edita
    o cadastro de qualquer associado (mantém o quadro social atualizado).
- **Meus Dados Cadastrais** (`#/perfil`) — formulário de cadastro individual.
- **Financeiro** (`#/financeiro`) — mensalidades trimestrais e jantares/reuniões
  semanais, com status Pago/Pendente.
- **Publicar na Timeline** (`#/publicar`) — restrito a Presidente, Secretaria,
  Tesouraria e Protocolo, conforme solicitado. Permite anexar uma foto ou vídeo
  real do dispositivo (funciona de verdade no navegador, via seleção de
  arquivo — sem precisar de backend para o piloto).
- **Quadro de Associados** (`#/associados`) — consulta (e edição para a
  Secretaria) do efetivo do clube.

## Identidade visual

Paleta baseada nas cores institucionais do Rotary (azul royal + dourado), em
layout enxuto — sem os módulos de recreação do Clube Pinheiros, já que o Rotary
é uma organização de serviço, não um clube recreativo. Estrutura de cargos
(Presidente, Secretário, Tesoureiro, Diretor de Protocolo) e terminologia
(classificação profissional, companheirismo, reunião semanal) seguem o padrão
usado pelos clubes Rotary.

## Limitações deste piloto (propositais)

- Dados fictícios — sem persistência real (login e cadastro são simulados no navegador).
- Sem autenticação, banco de dados ou pagamento real.
- Objetivo único: validar com a diretoria a estrutura, os fluxos e as permissões
  antes de investir no desenvolvimento completo.

## Próximos passos (se aprovado)

Seguindo o `Engineering Blueprint` do projeto — stack TypeScript end-to-end
(NestJS + PostgreSQL + React), autenticação server-side com senha própria por
associado, RBAC real para os quatro perfis, upload de comprovantes/controle de
pagamento no financeiro, e deploy em VPS com Docker Compose atrás de HTTPS.
