<!-- copilot:commit-message-instructions:start -->
Escreva a mensagem de commit em Português (pt-BR).
Formato: <tipo>(escopo opcional)!: resumo curto no imperativo (sem ponto final).
Tipos permitidos: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.
Resumo <= ~72 caracteres; verbo no imperativo (adiciona, corrige, atualiza, remove, melhora).
Usar '!' OU linha 'BREAKING CHANGE:' no corpo para mudança incompatível.
Não repetir informações óbvias; evitar termos vagos (ex: ajustes, update); ser específico.
Corpo opcional: explica o porquê, impactos, riscos; quebrar linhas (~72 colunas); listas com '- '.
Footer: 'Closes #123' / 'Refs #456'. Ordem: título, linha em branco, corpo, linha em branco, footers.
Revert: 'revert: <hash/assunto anterior>' + motivo no corpo.
Sem dados sensíveis ou nomes pessoais; usar papéis ou módulos. Escopo só se agrega clareza.
Não duplicar o tipo no resumo.
<!-- copilot:commit-message-instructions:end -->

# Regras de Mensagens de Commit (Conventional Commits – pt-BR)

Estas regras padronizam mensagens de commit para clareza, automação (changelog, versionamento semântico) e revisão rápida. Copie/importe a seção "Instruções para o Copilot" em `github.copilot.chat.commitMessageGeneration.instructions`.

---

## 1. Formato da Linha de Título

```
<tipo>(<escopo opcional>)<! opcional>: <resumo curto no imperativo>
```

Regras:
* Máx. ~72 caracteres (ideal) no resumo; sem ponto final.
* Verbo no imperativo afirmativo em minúsculas (ex: adiciona, corrige, refatora, atualiza, remove, melhora).
* Usar `!` antes dos dois-pontos para breaking change, ou detalhar no corpo com `BREAKING CHANGE:`.
* Escopo opcional: descreve módulo / camada / pacote (ex: api, auth, ui, core, build, infra).

## 2. Tipos Permitidos

| Tipo      | Uso                                                                 |
|-----------|----------------------------------------------------------------------|
| feat      | Adição de funcionalidade para o usuário                             |
| fix       | Correção de defeito                                                 |
| docs      | Apenas documentação                                                 |
| style     | Formatação (espaços, ponto e vírgula, lint) sem alterar lógica       |
| refactor  | Mudança interna sem alterar comportamento externo                    |
| perf      | Melhoria de performance                                             |
| test      | Adição/ajuste de testes                                             |
| build     | Mudanças em build, dependências, ferramentas                         |
| ci        | Configuração de pipelines / integrações contínuas                   |
| chore     | Tarefas diversas sem impacto em produto (ex: bump de versão)        |
| revert    | Reversão de commit anterior                                         |

## 3. Exemplos

```
feat(api): adiciona endpoint de exportação CSV
fix(auth): corrige expiração antecipada do token
refactor(core): simplifica cálculo de taxas
perf(cache): reduz latência reutilizando conexões
feat(db)!: migra esquema para suportar multi-locação
revert: revert 1a2b3c4 (remove suporte legado a X)
```

## 4. Corpo (Opcional, Recomendado)
Objetivo: explicar o "porquê", contexto, impacto e trade-offs — não repetir o óbvio do diff.

Boas práticas:
* Separar do título por **uma** linha em branco.
* Quebrar linhas a cada 72 colunas para melhor diffs e ferramentas.
* Usar listas com `- ` para pontos múltiplos.
* Explicar comparando: "Antes:" / "Depois:" quando agrega clareza.

Exemplo de corpo com breaking change:
```
BREAKING CHANGE: requer executar a migration X antes do deploy; altera colunas Y/Z.
```

## 5. Rodapé (Footer)
Colocar após corpo (se existir) separado por uma linha em branco.

Elementos:
* Referências a issues/PR: `Closes #123`, `Refs #456`.
* Metadata adicional: `Co-authored-by: <nome> <email>` (evite nomes se política exigir anonimização).

## 6. Breaking Changes
Tipos de alterações que rompem compatibilidade devem ter:
1. `!` no cabeçalho **ou**
2. Linha iniciada com `BREAKING CHANGE:` no corpo (descrição clara de impacto, passos de migração).

## 7. Reverts
Formato:
```
revert: <hash curto> <título original opcional>

Motivo da reversão e, se possível, plano de correção.
```

## 8. Anti‑Padrões (Evitar)
* Resumos vagos: "ajustes", "correções diversas", "update" sem contexto.
* Misturar múltiplos tipos em um commit grande (prefira commits atômicos).
* Colocar número de issue na linha de título (deixe para o footer).
* Repetir o tipo no resumo (ex: "feat: adiciona nova feature de...").
* Incluir dados sensíveis ou nomes de pessoas sem necessidade.

## 9. Checklist Rápido Antes de Comitar
| Item | OK? |
|------|-----|
| Tipo válido | ☐ |
| Escopo agrega clareza (ou omitido se redundante) | ☐ |
| Resumo no imperativo, <= ~72 chars, sem ponto final | ☐ |
| Sem repetir informações óbvias | ☐ |
| Corpo explica o porquê (se necessário) | ☐ |
| BREAKING CHANGE declarado corretamente | ☐ |
| Footers para issues/refs adicionados | ☐ |

## 10. Template (Preencher)
```
<tipo>(<escopo>): <resumo>

<contexto / motivação>
<detalhes técnicos>
<Antes:>
<Depois:>

BREAKING CHANGE: <descrição> (se aplicável)

Closes #<id>
Refs #<id>
```

## 11. Instruções para o Copilot
Para que o Copilot use diretamente este arquivo, configure em `.vscode/settings.json` (ou nas configurações de usuário):

```jsonc
{
	"github.copilot.chat.commitMessageGeneration.instructions": { "file": "COMMIT_RULES.md" }
}
```

O Copilot extrairá somente o bloco delimitado por `<!-- copilot:commit-message-instructions:start -->` e `<!-- copilot:commit-message-instructions:end -->`. Ajuste o bloco conforme necessário; mantenha as diretrizes em linhas únicas para melhor interpretação.

## 12. FAQ Rápido
**Quando usar refactor vs perf?** Use `perf` se o objetivo primário é desempenho mensurável; do contrário `refactor`.

**Uso de chore para atualizar dependências?** Sim, exceto se impacto direto em build (então `build`).

**Commits de merge?** Preferir squash + mensagem manual seguindo estas regras.

---

> Última atualização: 2025-08-20

