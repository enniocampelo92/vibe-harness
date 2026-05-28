---
name: vibe-harness
description: Guia universal para estabelecer um Harness de Desenvolvimento e Validação (Testes, Simuladores, Tipagem e Verificação) ao atuar em modo Vibe Coding. Garante que mudanças complexas feitas por IA sejam verificadas de forma determinística e segura em qualquer projeto sob a arquitetura A.N.T.
---

# Vibe Coding Harness Skill (Universal)

Esta skill define o protocolo universal para implementar, respeitar e utilizar um **Harness de Desenvolvimento e Validação** em qualquer projeto, blindando a base de código durante ciclos de desenvolvimento rápidos guiados por IA (Vibe Coding).

---

## 1. Mapeamento Arquitetural A.N.T. (Apresentação, Navegação, Dados) no Harness

O Harness deve garantir a integridade de qualquer projeto estruturado sob a arquitetura de camadas:

### A. Apresentação (Presentation / UI)
* **Objetivo**: Proteger a consistência visual, o design system e a experiência do usuário (UX).
* **Diretrizes Universais**:
  - **Varredura de Tokens**: A IA deve ler a especificação de estilo do projeto (tokens de cores, tipografia, bordas, sombras, espaçamentos e transições) antes de criar ou modificar componentes.
  - **Fidelidade de Componentes**: Respeitar estritamente o layout guide local (ex: guias em `.md`, arquivos de configuração de CSS/Tailwind, ou bibliotecas de UI padronizadas).
  - **Transições e Efeitos**: Validar se as animações de hover, estados ativos, e carregamento (loaders/skeletons) são fluidas e consistentes com o padrão do projeto.
  - **Dublês de Componentes**: Se necessário, criar rotas de testes visuais ou sandboxes para validar a UI em isolamento.

### B. Navegação / Aplicação (Application / Lógica de Fluxo)
* **Objetivo**: Assegurar o gerenciamento de estados, fluxos de dados em runtime, hooks customizados, serviços e chamadas de API.
* **Diretrizes Universais**:
  - **Gerenciamento de Estado**: Validar se o estado global ou local é atualizado corretamente, garantindo que não ocorra vazamento de contexto entre escopos (ex: trocar de ID de cliente, loja, ou usuário deve limpar estados anteriores).
  - **Prevenção de Fugas de Estado**: Verificar e corrigir *stale closures* (fechamentos desatualizados de escopo) e loops infinitos de renderização (evitando skeletons infinitos).
  - **Dublês de Navegação/Contexto**: Simular estados de autenticação e parâmetros de rota para testar os fluxos de navegação de forma determinística.

### C. Dados (Data / Lógica de Domínio)
* **Objetivo**: Garantir a estabilidade e o determinismo das regras de negócio, integrações, esquemas de dados e banco de dados.
* **Diretrizes Universais**:
  - **Determinismo**: Regras de negócio essenciais e cálculos matemáticos devem ser isolados em funções puras ou scripts determinísticos de fácil execução no terminal.
  - **Validação de Schemas**: Garantir que as estruturas que chegam de APIs externas ou planilhas passem por validações rigorosas antes de entrar no estado da aplicação.
  - **Motores de Simulação (Mocks)**: Criar scripts locais para gerar dados simulados que alimentem a aplicação em ambiente de testes.

---

## 2. Prevenção de Erros de Sintaxe, Auto-Correção e Memorização

A IA deve agir com tolerância zero para erros de sintaxe ou compilação, estruturando um ciclo de aprendizado contínuo.

### Checagem Proativa Rígida
* **Validação Pré-Conclusão**: Antes de finalizar qualquer alteração ou entrega, a IA deve rodar comandos locais de compilação e qualidade de código aplicáveis ao ecossistema do projeto (ex: `tsc --noEmit`, `npm run build`, linters, ou suítes de teste de regressão).
* **Verificação de Importações**: Validar caminhos relativos/absolutos de arquivos e importações de pacotes.

### Loop de Auto-Correção e Aprendizado (Memorização)
Se um erro de sintaxe, compilação TypeScript, falha de linter ou quebra de teste for identificado:
1. **Diagnóstico Imediato**: Parar a implementação de novas funcionalidades. Isolar e analisar a mensagem de erro do interpretador/compilador.
2. **Correção Limpa**: Corrigir o código de forma elegante, respeitando as boas práticas e o design arquitetural do projeto.
3. **Registro e Memorização**: 
   - A IA deve documentar o erro e a correção no histórico de atualizações do projeto (ex: arquivo de changelog na raiz, logs de atualizações como `LOG_DE_ATUALIZACOES.md`, ou notas internas em `.planning/`).
   - O histórico de lições aprendidas deve ser consultado em futuras tarefas para **evitar repetir o exato mesmo erro** no contexto do projeto corrente.

---

## 3. Fluxo de Trabalho do Vibe Coding Harness

Sempre que esta skill for invocada, o ciclo de desenvolvimento segue este fluxo:

```mermaid
graph TD
    A[Início do Vibe Coding] --> B[Estudo da Camada A.N.T. no Projeto]
    B --> C[Mapeamento / Criação do Harness de Validação]
    C --> D[Escrita da Feature & Escrita do Harness]
    D --> E[Execução de Testes locais, Linter & Compilação]
    E -->|Erro / Falha| F[Diagnóstico, Auto-Correção & Memorização]
    F --> D
    E -->|Sucesso / Sem Erros| G[Validação Visual & UX]
    G --> H[Registro no Histórico de Atualizações / Changelog]
    H --> I[Entrega do Recurso Validado]
```

### Protocolo de Fechamento de Tarefas
1. **Validar Apresentação**: Comparar a UI gerada com os tokens do projeto e verificar a responsividade e transições.
2. **Validar Navegação**: Garantir que as transições de estado limpam dados antigos de forma correta e sem loops.
3. **Verificar Compilação**: Rodar compiladores e linters no terminal para atestar erro zero.
4. **Atualizar Histórico**: Registrar as implementações e correções detalhadamente no arquivo de logs de atualizações do projeto.
