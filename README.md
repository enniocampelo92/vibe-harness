# Vibe Coding Harness Skill (Universal)

Este repositório contém a skill **Vibe Coding Harness**, uma especificação universal de segurança e ciclo de feedback para agentes de Inteligência Artificial (como Claude, Gemini, Antigravity, Cursor, etc.) projetada especificamente para o desenvolvimento acelerado orientado a IA (**Vibe Coding**).

A skill instrui a IA a trabalhar sob a arquitetura **A.N.T. (Apresentação, Navegação, Dados)**, a realizar checagens ativas de sintaxe/tipagem TypeScript e a seguir um ciclo rígido de auto-correção e memorização de erros.

---

## 🚀 Como Instalar em Qualquer Projeto (Quick Start)

Para instalar automaticamente esta skill no seu projeto atual, abra o terminal na raiz do projeto e execute **apenas um** dos métodos abaixo:

### Método A: Usando Git (Recomendado & Universal)

Este método clona o repositório diretamente na pasta destino de skills do seu agente de IA:

```bash
git clone https://github.com/enniocampelo92/vibe-harness.git .agent/skills/vibe-harness
```

* **Vantagem:** Muito fácil de atualizar no futuro executando `git pull` dentro de `.agent/skills/vibe-harness`.

---

### Método B: Via PowerShell (Apenas para Windows - Download Direto)

Se você estiver no Windows e quiser baixar apenas o arquivo `SKILL.md` sem criar um repositório git secundário dentro do seu projeto:

```powershell
powershell -Command "New-Item -ItemType Directory -Force -Path .agent\skills\vibe-harness; Invoke-WebRequest -Uri 'https://raw.githubusercontent.com/enniocampelo92/vibe-harness/main/SKILL.md' -OutFile .agent\skills\vibe-harness\SKILL.md"
```

---

## 🛠️ Como Funciona?

A skill é estruturada em três pilares fundamentais para blindar sua base de código enquanto você programa em alta velocidade:

1. **Mapeamento Arquitetural A.N.T.**:
   * **Apresentação (UI/UX):** Garante a conformidade visual com o design system, espaçamentos, transições e regras de loaders.
   * **Navegação (Aplicação):** Evita vazamentos de estados globais, previne *stale closures* e loops infinitos de renderização.
   * **Dados (Domínio):** Mantém a lógica de negócio pura, determinística e valida schemas de entrada de dados.

2. **Tolerância Zero para Erros de Sintaxe**:
   * Exige que a IA execute a compilação local (`npm run build`, `tsc --noEmit` ou linters) antes de dar qualquer entrega como concluída.

3. **Loop de Auto-Correção e Memorização**:
   * Se a IA cometer um erro de sintaxe ou compilação, ela deve parar, diagnosticar a causa raiz, corrigir elegantemente e documentar a lição aprendida nos logs do projeto para **não repetir o mesmo erro** nas tarefas seguintes.

---

## 💡 Como Invocar a Skill no Chat

Após instalar a skill no seu projeto, você pode simplesmente instruir a sua IA:

> *"Use a skill `vibe-harness` para planejar e validar o desenvolvimento deste recurso."*

Ela lerá as instruções em `SKILL.md` automaticamente e adotará este rigoroso fluxo de desenvolvimento seguro!
