# Espanso — versionado aqui, aplicado por máquina

Esta pasta é a **verdade** dos atalhos de texto (snippets) do CEO. O que roda no
computador é uma **cópia** dela.

```
espanso/
  config/default.yml   ← preferências (o que vale em toda máquina)
  match/base.yml       ← TODOS os atalhos, um arquivo, com comentário de assunto
```

Nada de segundo arquivo de atalhos. Um atalho novo é **uma linha** em
`match/base.yml`, com gatilho no formato `.palavra` (ponto, não dois-pontos).
O porquê da convenção está na skill `atalhos-de-texto-no-celular`; o formato
YAML e a validação, na skill `espanso`.

> Prefixo de seção (`:p-` / `:t-` / `:a-`) foi **revogado em 11/12/2026** — era
> camada que o dono não usava. Comentário de assunto pode continuar; prefixo, não.

## ⚠️ Regra de dono único do histórico (não violar)

**Só a VPS commita este arquivo.** O Syncthing **transporta**; ele não commita.

Antes de tudo: **`dotfiles/` é um repositório git próprio** (no repo LifeOS ele
aparece como *gitlink* — o lifeos guarda o ponteiro, não o conteúdo). Quem
commita isso aqui está commitando no repo `dotfiles`, não no `lifeos`; o ponteiro
no lifeos é atualizado pelo watcher junto (`chore(dotfiles): ponteiro em …`).

O motivo é concreto: git e Syncthing na mesma pasta brigam. O Syncthing copia o
`.git` junto, e se **duas** máquinas commitarem o mesmo arquivo os históricos
divergem — e o Syncthing **não resolve merge**, ele cria `sync-conflict` e você
fica com duas versões da verdade, cada uma apontando para um lado.

O padrão que funciona, e o que está valendo:

| Papel | Quem faz |
|---|---|
| Editar o atalho | qualquer máquina (o CEO edita no desktop) |
| Transportar o arquivo | **Syncthing** — tempo real, sem clone, sem pull |
| **Commitar** | **só a VPS** — `scripts/watch-skills-commit.sh`, que vigia `dotfiles/espanso` (ver `scripts/watch-paths.conf`) |
| Aplicar na máquina | `chezmoi` (Linux `~/.config/espanso` · macOS `~/Library/Application Support/espanso` · Windows `%APPDATA%\espanso`) |

Se um dia a VPS deixar de ser a dona do histórico, **pare o watcher antes**, não
depois: dois donos ao mesmo tempo é justamente o caso que gera `sync-conflict`.

## Pastas do Syncthing ficam fora do git

`.stfolder/` e `.stversions/` são **estado da máquina**, não conteúdo. Estão no
`.gitignore` da raiz deste repositório. A pasta sincronizada em si **não** é
ignorada — ela é o conteúdo.

## O que esta pasta NÃO é

- **Não** é instalação do Espanso: o programa é pacote do sistema
  (`provisionamento/<plataforma>/packages.yaml`), não arquivo daqui.
- **Não** configura o Syncthing: transporte é decisão do CEO e não se configura
  de dentro do repositório.
