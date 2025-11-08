# Fluxo de Trabalho do Projeto (Guia de Contribuição)

Este guia descreve o ciclo de vida ideal para desenvolver e integrar alterações neste repositório, garantindo um ambiente estável e organizado.

---

## 1. Configuração Inicial e Preparação

O trabalho deve ser isolado e não deve ser feito diretamente nas branches principais (`main` ou `develop`).

### 1.1 Clonagem ou Fork

Se você deseja contribuir para este repositório público, o primeiro passo é criar um **Fork** (cópia remota) para a sua própria conta no GitHub. Um fork permite que você realize alterações de forma livre sem afetar o projeto original.

```bash
# Clone o seu fork para a sua máquina local
git clone https://github.com/seu-usuario/nome-do-repositorio.git
cd nome-do-repositorio
```

### 1.2 Criando uma Branch de Trabalho

A branch principal (`main`) serve para receber código que já foi testado e consolidado. Por isso, você sempre deve criar uma branch nova para isolar seu trabalho:

```bash
# Crie e troque para uma nova branch a partir da branch que você clonou
git checkout -b nome-da-sua-branch
```

**💡 Dica:** Use padrões de nomenclatura para autodescrever o que a branch faz:
- `docs/` - para documentação
- `feat/` - para novas funcionalidades
- `fix/` - para correções de bugs

**Exemplo:** `git checkout -b docs/atualiza_readme`

---

## 2. Ciclo de Mudanças Local

Com a branch criada, você está pronto para fazer alterações e registrar seus checkpoints (commits).

### 2.1 Crie ou Modifique Arquivos
Edite os arquivos do projeto conforme necessário.

### 2.2 Verifique o Status

```bash
# Veja quais arquivos foram modificados
git status

# Para ver as alterações detalhadas antes do commit
git diff nome_do_arquivo
# ou
git diff
```

### 2.3 Encene (Stage)

```bash
# Adicione os arquivos modificados e novos ao "palco" para o próximo commit
git add .
# ou adicione arquivos específicos
git add nome_do_arquivo
```

### 2.4 Commite as Alterações

O commit é um checkpoint (salvamento) que congela o estado atual dos seus arquivos.

```bash
# Use uma mensagem clara e concisa
git commit -m "Mensagem descritiva do que foi alterado"
```

---

## 3. Sincronização e Proposta de Alteração

Após realizar um ou mais commits localmente, você precisa enviar as alterações para o seu repositório remoto (fork) e propor que elas sejam incluídas no projeto original.

### 3.1 Publique a Branch (Push)

```bash
# Envie a branch local e seus commits para o seu repositório no GitHub
git push origin nome-da-sua-branch
```

### 3.2 Abra um Pull Request (PR)

1. Vá até o GitHub, no seu fork
2. O sistema deve indicar que sua nova branch tem alterações para serem propostas
3. Clique em **"Compare and Pull Request"**

**ℹ️ Sobre o PR:**
- O PR é a sua proposta de mesclagem (o merge remoto)
- Defina a branch de destino (base) do repositório original (ex: `develop`)
- Se houver conflitos, eles serão sinalizados e devem ser resolvidos

### 3.3 Merge

Após a revisão e aprovação, o mantenedor do projeto mesclará suas alterações na branch base.

---

## 4. Manutenção e Limpeza

### 4.1 Atualizando sua Branch Local

É crucial manter sua branch local atualizada com o projeto remoto, especialmente antes de iniciar um novo trabalho ou antes de um push.

```bash
# Traga as alterações mais recentes da branch develop do remoto
git pull origin develop
```

> **Nota:** O comando `pull` é como um `merge` que recebe as alterações da origem.

### 4.2 Limpando a Branch

Após o seu Pull Request ser aceito e mesclado, a branch de feature já cumpriu sua função e deve ser deletada no GitHub (remoto) e na sua máquina (local) para manter a organização.

```bash
# Deletar localmente (certifique-se de estar em outra branch)
git checkout main
git branch -d nome-da-sua-branch

# Deletar remotamente
git push origin --delete nome-da-sua-branch
```

> **⚠️ Nota:** Se o merge tiver sido concluído, a exclusão da branch local não resultará em perda de dados.

---

## Resumo do Ciclo de Mudanças (Local)

Para quem já tem familiaridade com Git, o ciclo de trabalho local não muda, independente da branch:

| Ação Local | Comando Git | Propósito (Checkpoint) |
|------------|-------------|------------------------|
| **Modificar/Criar** | (Edição de Arquivos) | Preparação do código |
| **Encenar** | `git add .` | Definir o que será incluído no save |
| **Commitar** | `git commit -m "Mensagem"` | Criar o checkpoint local (versão) |
| **Enviar** | `git push origin [branch]` | Sincronizar o save local com o remoto |

---

## 🙏 Agradecimentos

Este guia foi desenvolvido com base nos ensinamentos do professor **Téo Calvo** (TeoMeWhy), referência em Ciência de Dados e Git/GitHub na comunidade brasileira.

**Conheça o trabalho do Téo:**
- 🎥 [Canal no YouTube - Téo Me Why](https://www.youtube.com/@TeomewHy)
- 💼 [LinkedIn](https://www.linkedin.com/in/teocalvo/)
- 🐙 [GitHub](https://github.com/TeoMeWhy)
- 🌐 [Site Oficial - Téo Me Why](https://www.teomewhy.org/)

---

## 📚 Recursos Adicionais

- [Documentação Oficial do Git](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)

---

**Dúvidas ou sugestões?** Sinta-se a vontade para abrir uma inssue ou entrar em contato!