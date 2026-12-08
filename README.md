# 🖥️ WebTerm PT — Simulador Interativo de Terminal Linux Completo

![Badge Status](https://img.shields.io/badge/Status-Concluído-3fb950?style=flat-square)
![Badge License](https://img.shields.io/badge/Licença-MIT-58a6ff?style=flat-square)
![Badge Tech](https://img.shields.io/badge/Stack-HTML5%20%7C%20TailwindCSS%20%7C%20Vanilla%20JS-bc8cff?style=flat-square)
![Badge Commands](https://img.shields.io/badge/Comandos-70%2B%20Suportados-d29922?style=flat-square)

O **WebTerm PT** é um simulador interativo de terminal Linux (estilo Ubuntu 24.04 LTS) executado 100% no navegador, sem necessidade de backend ou instalação. Projetado para estudantes, entusiastas e administradores de sistemas praticarem comandos reais em um ambiente seguro (*sandbox*) e totalmente em português.

---

## ✨ Funcionalidades Principais

* **🐚 Motor Shell Completo:** Suporte a encadeamento de comandos (`&&`, `;`), *pipes* (`|`), redirecionamento de saída (`>`, `>>`), expansão de variáveis de ambiente (`$USER`, `$HOME`, etc.), *aliases* dinâmicos e histórico navegável (`↑` / `↓`).
* **📁 Sistema de Arquivos Virtual (VFS):** Estrutura realista (`/home/estudante`, `/etc`, `/var/log`, `/tmp`) com suporte a permissões (`rwx`), proprietários, arquivos ocultos e sincronização visual em tempo real na aba **Arquivos**.
* **📝 Editores e Visualizadores Modais Integrados:** Interface interativa sobreposta para `nano`, `vim`, `less`, `htop`/`top`, `man` e `crontab -e` com atalhos de teclado (`Ctrl+O`, `Ctrl+X`, `Esc`).
* **🏆 Sistema de 10 Missões Práticas:** Desafios guiados com verificação automática e feedback via notificações *toast* para fixar conceitos de administração Linux.
* **📚 Catálogo Clicável de 70+ Comandos:** Folha de dicas (*Cheat Sheet*) categorizada e filtrável com execução instantânea em 1 clique.
* **⌨️ Autocompletar Inteligente (`TAB`) & Suporte Mobile:** Preenchimento automático de comandos e caminhos de arquivos, além de barra de atalhos rápidos (`TAB`, `↑`, `↓`, `/`, `-`, `|`, `^C`) para dispositivos *touch*.
* **🔄 Reset Instantâneo:** Botão dedicado para restaurar todo o sistema de arquivos, processos e missões ao estado original a qualquer momento.

---

## 🛠️ Categorias de Comandos Suportados (70+)

| Categoria | Comandos Disponíveis |
| :--- | :--- |
| **Navegação & Arquivos** | `ls`, `cd`, `pwd`, `mkdir`, `rmdir`, `touch`, `file`, `cp`, `mv`, `rm`, `ln`, `find`, `locate`, `shred` |
| **Texto & Editores** | `cat`, `less`, `head`, `tail`, `grep`, `sed`, `awk`, `cut`, `sort`, `wc`, `diff`, `tee`, `nano`, `vim` |
| **Compactação & Backup** | `tar` (`-czvf` / `-xzvf`), `zip`, `unzip` |
| **Usuários & Permissões** | `sudo`, `su`, `visudo`, `useradd`, `adduser`, `usermod`, `userdel`, `passwd`, `chmod`, `chown`, `whoami`, `id`, `groups` |
| **Processos & Hardware** | `ps`, `top`, `htop`, `kill`, `pkill`, `free`, `uptime`, `df`, `du`, `lsblk`, `mount`, `umount`, `jobs` |
| **Serviços & Logs** | `systemctl`, `journalctl`, `dmesg`, `crontab` |
| **Redes & Transferência** | `ip`, `ss`, `netstat`, `ping`, `traceroute`, `dig`, `nslookup`, `curl`, `wget`, `scp`, `rsync` |
| **Sistema & Utilitários** | `neofetch`, `uname`, `lsb_release`, `apt`, `dnf`, `yum`, `pacman`, `alias`, `unalias`, `man`, `whatis`, `which`, `history`, `watch`, `time`, `cal`, `date`, `clear`, `help`, `exit` |

---

## 🚀 Como Executar o Projeto

Por ser construído em um único arquivo HTML autocontido utilizando CDNs para estilização e ícones, não há etapas de *build* ou dependências para instalar:

1. **Clone o repositório:**
   ```bash
   git clone https://github.com/seu-usuario/webterm-pt.git
   ```
2. **Acesse a pasta do projeto:**
   ```bash
   cd webterm-pt
   ```
3. **Abra no navegador:**
   Dê um duplo clique no arquivo `index.html` ou utilize uma extensão como o *Live Server* no VS Code.

> **Dica:** Você também pode hospedar este projeto gratuitamente em segundos usando o **GitHub Pages**, **Vercel** ou **Netlify**.

---

## 🎯 Missões Inclusas na Plataforma

1. **Arquivos Ocultos:** Listar detalhes incluindo arquivos iniciados por `.` (`ls -la`).
2. **Segredo Descoberto:** Ler a *flag* oculta dentro de `.segredo` (`cat .segredo`).
3. **Estrutura de Pastas:** Criar o diretório `laboratorio` (`mkdir laboratorio`).
4. **Filtro de Logs:** Filtrar ocorrências de `ERROR` em `documentos/servidores.log` (`grep`).
5. **Compactação & Backup:** Empacotar a pasta `projetos` em `.tar.gz` (`tar -czvf`).
6. **Diagnóstico de Rede:** Inspecionar interfaces de rede (`ip a`) ou testar latência (`ping`).
7. **Processos e Memória:** Analisar processos ativos (`ps aux`) ou uso de RAM (`free -h`).
8. **Serviços Systemd:** Consultar status de daemons como `nginx` ou `ssh` (`systemctl status`).
9. **Informações do Sistema:** Exibir especificações visuais do ambiente (`neofetch`).
10. **Busca Avançada:** Localizar arquivos por extensão com `find` ou `locate`.

---

## 🧰 Tecnologias Utilizadas

* **HTML5 Semântico**
* **Tailwind CSS (via CDN)** — Design responsivo com paleta inspirada no tema *GitHub Dark*.
* **JavaScript (ES6+ Vanilla)** — Parser de comandos, VFS em memória e gerenciamento de estado.
* **Lucide Icons** — Iconografia limpa e moderna.
* **Google Fonts** — Fontes `Fira Code` (terminal) e `Inter` (interface).

---

## 📄 Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para usar, modificar e distribuir para fins educacionais ou pessoais.
