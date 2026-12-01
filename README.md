
```markdown
# Git Scripts Config

Scripts práticos para configurar e remover usuário e e-mail global do Git no Windows (**PowerShell** e **CMD**), pensados para facilitar o uso em computadores compartilhados ou de laboratório e remover os dados ao final do uso.

##  Dados de exemplo

Antes de executar, substitua pelos seus dados reais:

- **Nome / Usuário Git:** `seu-usuario`
- **E-mail:** `seu.email@exemplo.com`

---

##  Scripts incluídos

### PowerShell

#### `configurar-git.ps1`
Configura automaticamente seu usuário e e-mail do Git globalmente.

```powershell
# configurar-git.ps1
# Script para configurar usuário e e-mail do Git globalmente

$name = "seu-usuario"
$email = "seu.email@exemplo.com"

git config --global user.name "$name"
git config --global user.email "$email"

Write-Host "Configurações definidas com sucesso!"
Write-Host "Usuário Git: $name"
Write-Host "E-mail Git: $email"

```

Execução:

```powershell
./configurar-git.ps1

```

#### `remover-git-usuario.ps1`

Remove as configurações globais `user.name` e `user.email` do Git.

```powershell
# remover-git-usuario.ps1
# Script para remover as configurações globais user.name e user.email do Git

$name = git config --global user.name

if ($name) {
    git config --global --unset user.name
    Write-Host "A configuração global 'user.name' foi removida com sucesso."
} else {
    Write-Host "Nenhuma configuração global de 'user.name' encontrada."
}

$email = git config --global user.email

if ($email) {
    git config --global --unset user.email
    Write-Host "A configuração global 'user.email' foi removida com sucesso."
} else {
    Write-Host "Nenhuma configuração global de 'user.email' encontrada."
}

```

Execução:

```powershell
./remover-git-usuario.ps1

```

---

###  CMD (Batch)

#### `cmd-global.bat`

Configura o usuário e o e-mail do Git globalmente pelo Prompt de Comando.

```bat
@echo off
REM cmd-global.bat
REM Script para configurar usuario e e-mail do Git globalmente

set "name=seu-usuario"
set "email=seu.email@exemplo.com"

git config --global user.name "%name%"
git config --global user.email "%email%"

echo Configuracoes definidas com sucesso!
echo Usuario Git: %name%
echo E-mail Git: %email%
pause

```

#### `cmd-remover.bat`

Remove as configurações globais `user.name` e `user.email` do Git pelo Prompt de Comando.

```bat
@echo off
REM cmd-remover.bat
REM Script para remover as configuracoes globais user.name e user.email do Git

git config --global --get user.name >nul 2>&1
if %errorlevel%==0 (
    git config --global --unset user.name
    echo A configuracao global 'user.name' foi removida com sucesso.
) else (
    echo Nenhuma configuracao global de 'user.name' encontrada.
)

git config --global --get user.email >nul 2>&1
if %errorlevel%==0 (
    git config --global --unset user.email
    echo A configuracao global 'user.email' foi removida com sucesso.
) else (
    echo Nenhuma configuracao global de 'user.email' encontrada.
)
pause

```

```

### O que foi ajustado em relação ao rascunho anterior:
* **Separação clara entre PowerShell e CMD:** no rascunho colado, os blocos do CMD estavam dentro da cerca de código do PowerShell e os comandos de execução (`./...`) também estavam dentro do bloco de código.
* **Uso de aspas no `set` do `.bat`:** `set "name=..."` evita problemas se houver espaços ou caracteres especiais no valor.
* **Dados de exemplo no README público:** evita deixar seu e-mail pessoal exposto diretamente na documentação do repositório.

Se quiser deixar seu e-mail real de volta ou ajustar o nome de algum arquivo `.bat`/`.ps1` para bater com o que está no repositório, é só avisar.

```
