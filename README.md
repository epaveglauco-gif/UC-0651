# Sebenta UC 0651 – Criar e simular circuitos lógicos

Sebenta virtual interativa da **UC 0651 – Criar e simular circuitos lógicos** (45 horas), disciplina de Sistemas Digitais, Turma 1C, ano letivo 2026/2027.

**Autor:** Glauco Barbosa · **Versão 1** · novembro de 2026

## Conteúdo desta versão

| Capítulo | Estado |
|---|---|
| 1. Objetivos e enquadramento da UC | ✅ desenvolvido |
| 2. Sistemas de numeração (conversões entre bases) | ✅ desenvolvido |
| 3. Aritmética binária | 🔜 próxima versão |
| 4. Códigos binários | 🔜 |
| 5. Álgebra de Boole | 🔜 |
| 6. Portas lógicas | 🔜 |
| 7. Tabelas de verdade e expressões lógicas | 🔜 |
| 8. Simplificação de circuitos lógicos | 🔜 |
| 9. Desenho e simulação de circuitos | 🔜 |
| 10. Implementação em breadboard | 🔜 |

### Atividades interativas
- Leitor de níveis lógicos TTL (0 / 1 / indefinido)
- Calculadora de combinações com *n* bits
- Explorador de pesos posicionais (bases 2, 8, 10, 16)
- Bits clicáveis com leitura em binário, decimal, octal e hexadecimal
- Cores em hexadecimal (#RRGGBB → R, G, B)
- Divisões sucessivas passo a passo
- Agrupamento de bits (3 → octal, 4 → hexadecimal)
- Ponte binária octal ⇄ hexadecimal
- Conversor universal
- Tabela de equivalências com modo treino
- Exercícios do livro com **correção automática**
- **Treino de conversões** com exercícios aleatórios e resolução passo a passo

Funciona sem internet, em computador e telemóvel, com modo claro/escuro e versão para impressão (botão da impressora → *Guardar como PDF*). O progresso fica guardado no browser de cada aluno.

## Publicar no GitHub Pages

1. Crie um repositório novo no GitHub (por exemplo `sebenta-uc0651`) e marque-o como **Public**.
2. Carregue os ficheiros `index.html` e `README.md` (**Add file → Upload files → Commit changes**).
3. Vá a **Settings → Pages**. Em *Build and deployment*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)**, e carregue em **Save**.
4. Ao fim de um ou dois minutos, a sebenta fica disponível em
   `https://<o-seu-utilizador>.github.io/sebenta-uc0651/`

## Atualizar para a versão seguinte

O conteúdo está todo em `index.html`. Cada capítulo é um bloco `<section class="chapter">` com comentários a separá-lo. Para acrescentar um capítulo:

1. Copie o bloco de um capítulo já feito e altere o `id` (ex.: `id="cap3"`) e o `data-track="cap3"`.
2. Acrescente a ligação no índice lateral (`<nav id="toc">`).
3. Para um exercício com correção automática, use:
   ```html
   <li class="ex-item">Enunciado…
     <div class="ans">
       <label>resposta <input data-ans="101101" data-b="2"></label>
       <button class="btn" data-check>Verificar</button>
       <button class="btn ghost" data-sol>Solução</button><span class="fb"></span>
     </div>
     <div class="sol">Resolução…</div>
   </li>
   ```
   `data-ans` é a resposta certa (os zeros à esquerda, os espaços e as maiúsculas/minúsculas são ignorados).

## Bibliografia
- Tocci, R., Widmer, N. e Moss, G. *Sistemas Digitais: Princípios e Aplicações*. Pearson.
- Floyd, T. *Sistemas Digitais: Fundamentos e Aplicações*. Bookman.
- Embarcados – embarcados.com.br
- Logisim-evolution – github.com/logisim-evolution
