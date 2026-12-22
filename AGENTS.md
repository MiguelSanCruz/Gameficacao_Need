# AGENTS.md

Este arquivo orienta agentes de IA e pessoas desenvolvedoras que trabalham no projeto **Gameficação Need** — um aplicativo de gamificação voltado para alunos de informática.

---

## 1. Visão Geral do Produto

O aplicativo tem como objetivo aumentar o engajamento, a retenção e a prática contínua de estudantes de cursos de informática (técnico, graduação ou cursos livres) por meio de mecânicas de jogos aplicadas ao aprendizado de tecnologia.

### Público-alvo
- **Alunos:** estudantes de informática aprendendo lógica de programação, desenvolvimento web/mobile, banco de dados, redes, sistemas operacionais e engenharia de software.
- **Professores / Mentores:** responsáveis por criar trilhas, publicar desafios, validar entregas e acompanhar a evolução das turmas.

### Pilares de Gamificação
- **XP e Níveis:** ganho de pontos de experiência ao concluir aulas, quizzes, desafios práticos e entregas de projetos.
- **Trilhas e Árvore de Habilidades (Skill Tree):** progressão por áreas (ex.: *Algoritmos*, *Front-end*, *Back-end*, *Banco de Dados*, *Redes & Infra*).
- **Missões e Desafios:**
  - Missões diárias/semanais para incentivar constância (*streaks*).
  - Desafios práticos de código, depuração (*bug hunting*) e quizzes teóricos.
- **Conquistas (Badges):** medalhas desbloqueáveis por marcos específicos (ex.: *"Primeiro Código"*, *"7 Dias de Foco"*, *"Zero Erros"*).
- **Rankings (Leaderboards):** classificação por turma, trilha ou temporada (semanal/mensal), com foco em competição saudável.
- **Loja / Recompensas (opcional):** uso de moedas virtuais ganhas em desafios para personalizar avatar, tema do perfil ou desbloquear dicas.

---

## 2. Estrutura Inicial do Repositório

Atualmente o repositório encontra-se vazio. Ao inicializar o projeto, mantenha uma organização clara separando responsabilidades:

```text
.
├── AGENTS.md           # Instruções e contexto do projeto para agentes
├── README.md           # Documentação principal de instalação e uso
├── docs/               # Especificações, regras de negócio e diagramas
├── src/                # Código-fonte da aplicação
│   ├── modules/        # Domínios (auth, users, missions, xp, badges, ranking)
│   ├── shared/         # Utilitários, tipos e componentes compartilhados
│   └── config/         # Configurações de ambiente e integrações
└── tests/              # Testes unitários, de integração e e2e
```

---

## 3. Regras de Negócio Essenciais

Ao implementar funcionalidades, respeite os seguintes princípios:
1. **Integridade do XP:** toda concessão de XP ou conquista deve ser registrada com origem e justificativa (evento auditável) no backend, nunca confiada apenas ao cliente.
2. **Idempotência:** concluir a mesma missão única ou quiz já finalizado não deve gerar XP duplicado.
3. **Justiça no Ranking:** rankings devem suportar filtros por turma/período e evitar que ações repetitivas triviais distorçam a pontuação.
4. **Feedback Imediato:** toda ação do aluno (acerto, erro, ganho de XP, subida de nível, badge desbloqueada) deve retornar dados claros para exibição visual na interface.
5. **Privacidade:** dados pessoais de alunos (e-mail, notas, identificação civil) não devem ser expostos em rankings públicos; utilize apelidos (*usernames*) e avatares.

---

## 4. Diretrizes para Agentes de IA

### Fluxo de Trabalho
- **Explore antes de alterar:** leia os arquivos existentes, dependências e padrões do projeto antes de propor ou escrever código.
- **Mudanças incrementais:** implemente uma funcionalidade ou correção de cada vez, mantendo o escopo focado e limpo.
- **Atualize a documentação:** ao definir a stack definitiva (linguagem, framework, banco de dados) ou adicionar scripts de build/teste, atualize este `AGENTS.md` e o `README.md`.

### Qualidade de Código
- Escreva código modular, legível e tipado sempre que a stack suportar.
- Evite duplicação de lógica; extraia regras compartilhadas (ex.: cálculo de nível a partir de XP) para módulos de domínio bem testados.
- Trate erros explicitamente e valide entradas de usuário na borda da API/aplicação.
- Crie ou atualize testes automatizados para novas regras de negócio (especialmente cálculo de XP, desbloqueio de badges e validação de missões).

### Idioma e Convenções
- **Comunicação e documentação do produto:** Português (pt-BR).
- **Código (identificadores, schemas, rotas e commits):** escolha um padrão consistente (preferencialmente inglês para código/rotas e pt-BR para textos de UI e docs) e mantenha-o em todo o projeto.
- Nunca faça commit de segredos, chaves de API, senhas ou arquivos `.env` com credenciais reais.

---

## 5. Comandos do Projeto

> **Nota:** Esta seção deve ser preenchida assim que a stack do projeto for configurada.

- **Instalação de dependências:** *(a definir)*
- **Execução em desenvolvimento:** *(a definir)*
- **Execução de testes:** *(a definir)*
- **Build de produção:** *(a definir)*
- **Lint / Formatação:** *(a definir)*
