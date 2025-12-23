1️⃣ Preparar a nova máquina
Instale o Neovim na nova máquina.
Instale o Git.
Se estiver usando macOS, você já deve ter o Fish instalado; caso contrário, instale também.
2️⃣ Clonar seu repositório de configuração do Neovim
Escolha a pasta .config/nvim do seu usuário:
# Faça backup se já existir algo nessa pasta
mv ~/.config/nvim ~/.config/nvim.backup

# Clone o repositório
git clone git@github.com:fefe221/vim-config.git ~/.config/nvim
Observação: Use SSH se você configurou a chave SSH, ou HTTPS com PAT se preferir.
3️⃣ Instalar o gerenciador de plugins lazy.nvim (se ainda não estiver instalado)
git clone --filter=blob:none https://github.com/folke/lazy.nvim.git \
  ~/.local/share/nvim/lazy/lazy.nvim
Isso garante que todos os plugins serão gerenciados automaticamente pelo Lazy.
4️⃣ Abrir o Neovim e instalar os plugins
nvim
Dentro do Neovim, execute:
:Lazy sync
Isso vai baixar e instalar todos os plugins listados na sua configuração (telescope, treesitter, mason, nvim-cmp, ruff, black, etc.).
5️⃣ Instalar LSPs e ferramentas externas
Você já tem no seu config:
Python/Django: pyright, black, isort, ruff
Lua: lua-language-server
Node.js (necessário para Telescope ou outras integrações)
Então, abra Neovim e rode:
:Mason
Use o painel do Mason para instalar todos os LSPs e ferramentas que aparecem como pendentes.
Dica: também instale Node.js via Homebrew, caso ainda não tenha:
brew install node
6️⃣ Testar
Abra qualquer projeto Python/Django.
Verifique se LSP está funcionando (atalhos de autocompletion, diagnostics).
Salve arquivos e veja se o Black e isort estão formatando automaticamente.
