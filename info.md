# Guia de Estudos — Noções de Informática (SELECON)

Este material teórico reúne os conteúdos das **320 questões iniciais** (`IDs 9500001` a `9500320`) somados às **80 novas questões de aprofundamento** (`IDs 9500321` a `9500400`), totalizando **400 questões** organizadas por blocos temáticos.

## Sumário

1. [Hardware, Memórias, Processamento e Periféricos](#1-hardware-memórias-processamento-e-periféricos)
2. [Sistemas Operacionais — Windows, Linux e PowerShell](#2-sistemas-operacionais--windows-linux-e-powershell)
3. [Editores de Texto — Word, LibreOffice Writer e Extensões](#3-editores-de-texto--word-libreoffice-writer-e-extensões)
4. [Planilhas Eletrônicas — Excel, LibreOffice Calc e Extensões](#4-planilhas-eletrônicas--excel-libreoffice-calc-e-extensões)
5. [Apresentações — PowerPoint, LibreOffice Impress e Extensões](#5-apresentações--powerpoint-libreoffice-impress-e-extensões)
6. [Internet, Navegadores, E-mail e Nuvem](#6-internet-navegadores-e-mail-e-nuvem)
7. [Redes de Computadores e Arquitetura TCP/IP](#7-redes-de-computadores-e-arquitetura-tcpip)
8. [Segurança da Informação, Malwares e Backup](#8-segurança-da-informação-malwares-e-backup)

---

## 1. Hardware, Memórias, Processamento e Periféricos

### 1.1 Conceitos Fundamentais e Modalidades de Processamento

* **Hardware:** Parte física do computador (placas, processador, memórias, discos, periféricos e cabos).
* **Software:** Parte lógica (programas, sistemas operacionais, aplicativos e instruções).
* **Firmware:** Conjunto de instruções operacionais gravadas diretamente em chips de memória não volátil no hardware (ex.: BIOS/UEFI da placa-mãe, software interno de roteadores e impressoras).

#### Modalidades de Processamento de Dados

1. **Processamento Online:** As informações são processadas no mesmo momento em que são registradas, sem necessidade de agrupar tarefas para depois, com interação direta entre o operador e o sistema.
   * *Exemplos:* Compras com cartão de crédito/débito, recarga de celular e transações via Pix.
2. **Processamento em Tempo Real (Real Time):** É extremamente imediato e sequenciado; o tempo de resposta curto é o fator mais crítico, gerando uma ação ou controle contínuo e automático.
   * *Exemplos:* Sistemas de GPS, piloto automático de aviões, controle de tráfego aéreo e detecção instantânea de fraudes bancárias.
3. **Processamento em Lote (Batch):** Os dados são coletados, armazenados e agrupados em lotes ao longo de um período para serem processados de uma só vez, geralmente em horários de menor movimento (como de madrugada).
   * *Exemplos:* Folha de pagamento de funcionários, emissão de faturas de água/luz e boletos bancários.
4. **Processamento Offline:** Não há conexão direta ou em tempo real entre o terminal de entrada e o servidor central. Os dados são salvos em um dispositivo intermediário (discos, fitas ou memória local) e enviados para processamento posteriormente.
   * *Exemplos:* Leituras de medidores ou cadastros locais sincronizados com a rede apenas mais tarde.

### 1.2 Arquitetura da CPU e Placa-Mãe

* **CPU (Unidade Central de Processamento):** Composta internamente por:
  * **ULA (Unidade Lógica e Aritmética):** Executa cálculos matemáticos e comparações lógicas.
  * **UC (Unidade de Controle):** Busca, decodifica e coordena a execução das instruções.
  * **Registradores:** Memórias internas ultrarrápidas e voláteis dentro da CPU que guardam os dados em processamento imediato.
* **GPU (Unidade de Processamento Gráfico):** Processador especializado em imagens, gráficos e renderização visual.
* **Chipset:** Conjunto de circuitos da placa-mãe responsável por controlar a comunicação entre CPU, memória RAM, barramentos e periféricos, definindo compatibilidades (frequência e tipo de RAM, suporte a dispositivos).
* **Barramento PCI Express (PCIe):** Slot interno de alta velocidade da placa-mãe usado para placas de vídeo e SSDs NVMe.
* **Fonte de Alimentação vs. Nobreak:**
  * **Fonte de Alimentação:** Converte corrente alternada (CA) da tomada em corrente contínua (CC) regulada para os componentes internos.
  * **Nobreak (UPS):** Possui bateria interna que fornece energia temporária em quedas de luz, permitindo salvar arquivos e desligar o equipamento com segurança.

### 1.3 Tipos de Memórias e Armazenamento (HD vs. SSD SATA vs. SSD NVMe)

| Tipo de Memória | Função Principal | Velocidade | Volátil? | Exemplo de Uso |
| :--- | :--- | :---: | :---: | :--- |
| **Registradores** | Guardar dados imediatos na CPU | Máxima | Sim | Circuitos internos da CPU |
| **Cache (SRAM)** | Auxiliar o processador com dados frequentes | Ultra-rápida | Sim | Cache **L1, L2, L3** da CPU |
| **Principal (DRAM)** | Executar programas e o Sistema Operacional | Rápida | Sim | Módulos **DDR4 / DDR5** |
| **ROM / EEPROM** | Inicializar o hardware básico (firmware) | Média | Não | Chip da **BIOS/UEFI** da placa-mãe |
| **Flash (SSD / NVMe)** | Guardar arquivos e programas sem partes móveis | Média-Alta | Não | Unidades internas SSD, pendrives e cartões SD |
| **HD (HDD Magnético)** | Guardar arquivos e programas em pratos giratórios | Lento | Não | Unidades de armazenamento interno tradicionais |

* **Comparativo SSD SATA vs. SSD NVMe:**
  * **SSD SATA:** Utiliza a interface SATA; é mais lento em comparação ao NVMe, alcançando velocidade de até **550 MB/s**.
  * **SSD NVMe:** Utiliza a interface **PCIe**; é muito mais rápido, com velocidades que podem passar de **3.000 MB/s**.
* **HDD (Disco Rígido):** Possui pratos magnéticos giratórios e braço mecânico. **Tempo de busca (*seek*):** deslocamento do braço até a trilha. **Tempo de latência:** giro do prato até o setor passar sob a cabeça de leitura.
* **Formatação:** Prepara a unidade criando um sistema de arquivos (NTFS, FAT32, ext4) para organizar os dados.

### 1.4 Periféricos, Conectores e Unidades de Medida

* **Somente Entrada:** Teclado, mouse, scanner (digitaliza papel), microfone, webcam.
* **Somente Saída:** Monitor comum (não tátil), impressora comum (laser, jato de tinta, térmica), caixa de som, **plotter** (imprime plantas e grandes formatos).
* **Híbridos (Entrada e Saída):** Impressora multifuncional, tela sensível ao toque (*touchscreen*), pendrive, HD externo.
* **Conectores e Cabos:**
  * **HDMI:** Transmite **simultaneamente áudio e vídeo digitais** de alta definição.
  * **SATA:** Cabo interno da placa-mãe para conectar HDDs e SSDs.
  * **PS/2:** Conector circular legado de 6 pinos (verde = mouse; roxo = teclado).
  * **P2 (3,5 mm):** Conector analógico de áudio para fones de ouvido e microfones.
  * **RJ-45:** Conector de rede Ethernet (cabo par trançado UTP) — *não* é equipamento multimídia audiovisual.
* **Tecnologia Assistiva (Galvão Filho e Damasceno):** A **colmeia acrílica** sobre o teclado classifica-se como **adaptação de hardware**.
* **Unidades de Medida:** **Bit** = `0` ou `1`; **1 Byte** = `8 bits`; Escala crescente: `Byte` $\rightarrow$ `KB` $\rightarrow$ `MB` $\rightarrow$ `GB` $\rightarrow$ `TB`.

---

## 2. Sistemas Operacionais — Windows, Linux e PowerShell

### 2.1 Atalhos Essenciais do Microsoft Windows (10 e 11)

| Atalho | Função no Windows |
| :--- | :--- |
| `Win + D` | Mostra ou oculta rapidamente a **Área de Trabalho** |
| `Win + M` | **Minimiza todas** as janelas abertas |
| `Win + Shift + M` | **Restaura/maximiza** de volta as janelas minimizadas |
| `Win + E` | Abre o **Explorador de Arquivos** |
| `Win + L` | **Bloqueia** imediatamente a sessão do computador |
| `Win + T` | Percorre os ícones fixados na **Barra de Tarefas** |
| `Win + U` | Abre as configurações de **Acessibilidade** |
| `Ctrl + Esc` | Abre o **Menu Iniciar** |
| `Ctrl + Shift + Esc` | Abre diretamente o **Gerenciador de Tarefas** |
| `Ctrl + Alt + Del` | Abre a **Tela de Segurança** (bloquear, trocar usuário, sair, Gerenciador de Tarefas) |
| `Alt + Tab` | Alterna entre janelas e programas abertos |
| `Alt + F4` | Fecha a janela ou o aplicativo ativo |
| `F2` | Renomeia o arquivo ou pasta selecionado |
| `Shift + Delete` | Exclui permanentemente sem enviar para a Lixeira |
| `Ctrl + C` / `Ctrl + X` / `Ctrl + V` | Copiar / Recortar / Colar |
| `Ctrl + A` | Seleciona todos os itens da janela/pasta no Explorador |
| `PrtSc` / `Alt + PrtSc` | Captura a tela inteira / Captura apenas a janela ativa |

### 2.2 Recursos, Arquivos e Segurança no Windows

* **Aero Snap vs. Aero Shake:** **Aero Snap** encaixa/redimensiona janelas nas bordas da tela; **Aero Shake** minimiza todas as outras janelas ao agitar a barra de título de uma janela com o mouse.
* **9 Caracteres Proibidos em Nomes de Arquivos/Pastas:** `\ / : * ? " < > |`
* **Lixeira:** Arquivos excluídos de **pendrives (unidades removíveis)** ou **unidades de rede** são apagados diretamente, sem ir para a Lixeira.
* **NTFS:** Suporta arquivos $> 4\text{ GB}$, criptografia nativa (**BitLocker** / EFS) e permissões **ACLs** (*Controle Total, Modificar, Leitura e Execução, Leitura, Gravação*).
* **Ferramentas Nativas:** **Microsoft Defender** (antivírus), **Hyper-V** (virtualização Pro/Enterprise), **Bloco de Notas** (`.txt`), **Paint** (imagens), **Cortana** (assistente Windows 10) e `Configurações > Hora e Idioma`.
* **Memória Virtual:** Usa disco como extensão da RAM via **paginação** (blocos de **tamanho fixo**) ou **segmentação** (blocos de **tamanho variável**).

### 2.3 Linux e Terminal (Linux vs. PowerShell)

* **Licenciamento Linux:** **Software Livre (GPL)** — liberdade para executar, estudar, modificar e redistribuir.
* **Diretórios Linux:** `/` (raiz única), `/home` (arquivos pessoais dos usuários), `/etc` (configurações globais do sistema) e `/dev` (dispositivos de hardware).
* **Ubuntu Gnome Disks (Discos):** Utilitário gráfico do Ubuntu para gerenciar discos e partições.

#### Tabela Comparativa de Comandos de Terminal (Linux vs. PowerShell)

| Ação | Linux (Bash) | PowerShell (Windows) |
| :--- | :--- | :--- |
| **Listar arquivos** | `ls` | `ls` (alias de `Get-ChildItem`) |
| **Navegar entre pastas** | `cd pasta` | `cd pasta` |
| **Voltar um nível** | `cd ..` | `cd ..` |
| **Voltar todo o caminho (raiz)** | `cd /` | `cd\` |
| **Criar pasta** | `mkdir pasta` | `mkdir pasta` |
| **Criar arquivo** | `touch arquivo.txt` | `New-Item arquivo.txt -Value "123"` |
| **Editar arquivo no terminal** | `nano arquivo.txt` | — |
| **Ler conteúdo de arquivo** | `cat arquivo.txt` | `cat arquivo.txt` |
| **Copiar item** | `cp arquivo.txt CAMINHO` | `cp arquivo.txt CAMINHO` |
| **Mover item** | `mv arquivo.txt CAMINHO` | `mv arquivo.txt CAMINHO` |
| **Renomear item** | `mv nome_antigo.txt novo_nome.txt` | `Rename-Item nome_antigo.txt novo_nome.txt` |
| **Deletar arquivo** | `rm arquivo.txt` | `rm arquivo.txt` |
| **Deletar pasta (recursivo)** | `rm -r PASTA` | `rm -r PASTA` |
| **Limpar tela** | `clear` | `clear` |
| **Mostrar diretório atual** | `pwd` | `pwd` |
| **Permissões / Dono / Senha / Disco** | `chmod` / `chown` / `passwd` / `df` | — |

---

## 3. Editores de Texto — Word, LibreOffice Writer e Extensões

### 3.1 Mnemônico das Guias/Abas do Pacote Office (`PAREI`)

* **Guias Comuns (Word, Excel e PowerPoint) — `PAREI`:**
  * **P** — Página Inicial
  * **A** — Arquivo
  * **R** — Revisão
  * **E** — Exibir (Exibição)
  * **I** — Inserir
* **Guias Específicas do Microsoft Word (`La / De / Co / Re`):**
  * **La — Layout:** Margens, orientação (**Retrato / Paisagem**), tamanho do papel, colunas, quebras de seção, hifenização, recuo e espaçamento entre parágrafos.
  * **De — Design:** Temas, cores, fontes padrão do documento, marca d'água, cor da página e bordas da página.
  * **Co — Correspondências:** Iniciar mala direta, criar envelopes e etiquetas.
  * **Re — Referências:** Sumário automático, notas de rodapé, inserir citação, bibliografia, legendas e índice.

### 3.2 Atalhos do Microsoft Word vs. LibreOffice Writer (PT-BR)

| Ação | Microsoft Word (PT-BR) | LibreOffice Writer (PT-BR) |
| :--- | :--- | :--- |
| **Novo documento** | `Ctrl + O` | `Ctrl + N` |
| **Abrir arquivo** | `Ctrl + A` | `Ctrl + O` |
| **Salvar** | `Ctrl + B` | `Ctrl + S` |
| **Salvar como...** | `F12` | `Ctrl + Shift + S` |
| **Selecionar tudo** | `Ctrl + T` | `Ctrl + A` |
| **Negrito** | `Ctrl + N` | `Ctrl + B` |
| **Itálico** | `Ctrl + I` | `Ctrl + I` |
| **Sublinhado** | `Ctrl + S` | `Ctrl + U` |
| **Centralizar** | `Ctrl + E` | `Ctrl + E` |
| **Alinhar à esquerda** | `Ctrl + Q` | `Ctrl + L` |
| **Alinhar à direita** | `Ctrl + G` | `Ctrl + R` |
| **Justificar** | `Ctrl + J` | `Ctrl + J` |
| **Localizar** | `Ctrl + L` | `Ctrl + F` |
| **Localizar e Substituir** | `Ctrl + U` (e `Ctrl + H` no padrão geral) | `Ctrl + H` |
| **Inserir Hiperlink** | `Ctrl + K` | `Ctrl + K` |
| **Ortografia e Gramática** | `F7` | `F7` |
| **Imprimir / Desfazer / Refazer** | `Ctrl + P` / `Ctrl + Z` / `Ctrl + Y` | `Ctrl + P` / `Ctrl + Z` / `Ctrl + Y` |

* **Outros Atalhos do Word:** `Shift + F3` (maiúsculas/minúsculas), `Ctrl + Shift + 8` (marcas de parágrafo), `Ctrl + Shift + +` (sobrescrito), `Ctrl + =` (subscrito), `Alt + X` (Unicode/ASCII), `Ctrl + Enter` (quebra de página), `Tab` na última célula da tabela (nova linha).
* **Writer:** Texto artístico chama-se **FontWork** (no Word é **WordArt**); possui ícone nativo para **Exportar diretamente como PDF** e extensão padrão **`.odt`**.

### 3.3 Extensões de Arquivos do Microsoft Word

* **`.docx`:** Documento padrão atual (Open XML).
* **`.docm`:** Documento habilitado para **macros**.
* **`.dotx` / `.dotm`:** **Modelos** de documento (sem macros / com macros).
* **`.doc` / `.dot`:** Formatos **legados** (versões 97–2003).

---

## 4. Planilhas Eletrônicas — Excel, LibreOffice Calc e Extensões

### 4.1 Operadores, Precedência e Referências

* **`!`** $\rightarrow$ Operador de referência a uma célula ou intervalo de outra planilha no **Excel** (`=Plan1!E3`). No **LibreOffice Calc** usa-se ponto **`.`** (`=Plan1.E3`).
* **`&`** $\rightarrow$ Operador de **concatenação** de textos (`=A1&" "&B1`).
* **`$`** $\rightarrow$ Operador de **referência absoluta/mista** (`$D$10` trava coluna e linha).
* **`:`** $\rightarrow$ Indica **"até"** (intervalo contínuo: `A1:A10`).
* **`;`** $\rightarrow$ Indica **"e"** (separa células ou argumentos individuais: `A1;A10`).
* **Precedência:** `( )` $\rightarrow$ `^` $\rightarrow$ `*` e `/` $\rightarrow$ `+` e `-`.

### 4.2 Principais Funções em Português

| Função | Sintaxe e Finalidade |
| :--- | :--- |
| **SOMA / MÉDIA** | `=SOMA(A1:A10)` e `=MÉDIA(A1:A10)` — Total e média aritmética simples. |
| **MED / MOD / MULT** | `MED` = mediana; `MOD(15;4)` = resto da divisão (`3`); `MULT` = multiplicação. |
| **MÁXIMO / MÍNIMO** | Retornam o maior e o menor número de um intervalo. |
| **MAIOR / MENOR** | Retornam uma posição específica no ranking (ex.: `=MAIOR(A1:A10;2)` traz o 2º maior valor). |
| **SE / SOMASE / CONT.SE** | Teste lógico condicional, soma condicional e contagem condicional. |
| **CONT.NÚM / CONT.VALORES** | `CONT.NÚM` conta apenas números/datas; `CONT.VALORES` conta qualquer célula não vazia. |
| **PROCV** | Procura na **primeira coluna à esquerda** e traz o dado na mesma linha. Ex.: `=PROCV(D2;A1:C10;2;FALSO)` ou `=PROCV(A5;A3:C7;3;1)`. O 4º argumento: **`0` ou `FALSO`** = correspondência **exata**; **`1` ou `VERDADEIRO`** = correspondência **aproximada**. |
| **PROCH** | Procura na **primeira linha superior** e traz o dado na mesma coluna. Ex.: `=PROCH(B3;A3:C7;4;0)`. |
| **HOJE / AGORA** | `=HOJE()` = somente data; `=AGORA()` = data e hora. |
| **ARRUMAR / EXATO** | `ARRUMAR` remove espaços extras; `EXATO` compara textos diferenciando maiúsculas/minúsculas. |

* **Atalhos e Erros:** `F2` (editar célula), `Shift + F3` (Inserir Função). `#DIV/0!` (divisão por zero), `#NOME?` (função escrita errada), `####` (coluna estreita).

### 4.3 Extensões de Arquivos do Microsoft Excel e Calc

* **`.xlsx`:** Planilha padrão atual (Open XML).
* **`.xlsm`:** Pasta de trabalho habilitada para **macros**.
* **`.xlsb`:** Planilha **binária** do Excel.
* **`.xltx` / `.xltm`:** **Modelos** de planilha (sem macros / com macros).
* **`.xls` / `.xlt`:** Formatos **legados** (versões 97–2003).
* **`.ods`:** Extensão padrão do LibreOffice Calc.

---

## 5. Apresentações — PowerPoint, LibreOffice Impress e Extensões

* **Guias:** **Design** (plano de fundo, temas, tamanho do slide), **Exibição** (**Slide Mestre** e *Classificação de Slides*), **Transições** (passagem entre slides), **Animações** (objetos internos), **Inserir** (**SmartArt**, áudio e vídeo), **Revisão** (`F7` e Comentários).
* **Atalhos:** `F5` (iniciar do 1º slide), `Shift + F5` (do slide atual), `Esc` (encerrar apresentação), `B` / `W` (tela preta/branca), `Ctrl + D` (duplicar slide/objeto), `Shift + Enter` (quebra de linha sem novo marcador).

### Extensões de Arquivos do Microsoft PowerPoint e Impress

* **`.pptx`:** Apresentação padrão atual (Open XML).
* **`.pptm`:** Apresentação habilitada para **macros**.
* **`.ppsx` / `.ppsm`:** Apresentações em modo de **exibição de slides (Show)** (sem macros / com macros).
* **`.potx` / `.potm`:** **Modelos** de apresentação (sem macros / com macros).
* **`.ppt` / `.pot`:** Formatos **legados** (versões 97–2003).
* **`.odp`:** Extensão padrão do LibreOffice Impress.

---

## 6. Internet, Navegadores, E-mail e Nuvem

### 6.1 Atalhos dos Navegadores (Chrome / Edge / Firefox)

* `Ctrl + D`: Adicionar página aos **Favoritos**.
* `F11`: Ativar/desativar modo **Tela Cheia**.
* `F12`: Abrir **DevTools** (Ferramentas do Desenvolvedor).
* `Ctrl + J` (ou `Ctrl + Alt + J` em atalhos alternativos): Abrir aba de **Downloads**.
* `Ctrl + L`: Focar na **barra de endereços**.
* `Ctrl + K`: Focar na **barra de pesquisa**.
* `Ctrl + Shift + Delete`: Abrir janela para **limpar dados de navegação**.
* `Ctrl + Shift + N` (Chrome/Edge) / `Ctrl + Shift + P` (Firefox): Nova **janela anônima**.
* `Ctrl + H` (Histórico), `Ctrl + W` (fechar guia), `Ctrl + N` (nova janela), `Ctrl + F` (localizar na página), `Ctrl + P` (imprimir).

### 6.2 Conceitos Web, E-mail e Nuvem

* **URL e Domínios:** Em `www.company.com.fr`, `fr` = TLD de país, `com` = **2LD** (domínio de segundo nível).
* **Download vs. Upload:** Download = baixar; Upload = enviar. **Cookies** (preferências/sessão) vs. **Cache** (cópias temporárias de arquivos estáticos).
* **E-mail:** Exige `@`; campos **Para**, **Cc** e **Cco (Bcc — oculto)**; pastas **Entrada** e **Spam**; protocolos **SMTP** (envio), **POP3** e **IMAP** (recebimento).
* **Nuvem e Colaboração:** **Google Drive**, **Google Workspace**, **Google Meet** (`Shift + C` legendas; limite gratuito de 100 participantes), **Microsoft Teams**, **Moodle** (AVA livre), **LinkedIn** (profissional) e **TikTok** (vídeos curtos).

---

## 7. Redes de Computadores e Arquitetura TCP/IP

### 7.1 Classificação por Abrangência Geográfica

* **PAN (Personal Area Network):** Comunicação entre dispositivos centrados em um único indivíduo em curtíssimo alcance (alguns metros), como smartphone, fone Bluetooth e smartwatch.
* **LAN (Local Area Network):** Área geográfica pequena e restrita (residência, escola, escritório ou único prédio).
* **CAN (Campus Area Network):** Interliga várias LANs em uma área maior que um único escritório, mas ainda delimitada, como um **campus universitário**, uma **base militar** ou um grande complexo de edifícios de uma mesma empresa.
* **MAN (Metropolitan Area Network):** Interliga unidades dentro de uma mesma cidade/região metropolitana.
* **WAN (Wide Area Network):** Grande abrangência geográfica interligando redes menores por cidades, estados, países ou continentes. O maior exemplo é a **Internet**.

### 7.2 Redes Privadas, Topologias, Equipamentos e Protocolos

* **Intranet** (privada interna), **Extranet** (extensão controlada a parceiros externos) e **VPN** (túnel criptografado em rede pública).
* **Topologia Estrela:** Ligação a um concentrador central (switch/hub). Falha em um cabo afeta só aquela máquina; falha no concentrador derruba toda a rede.
* **Equipamentos:** **Hub** (broadcast para todas as portas), **Switch** (encaminha por **MAC**), **Roteador** (interliga redes por **IP**).
* **Meios:** Cabo **UTP + RJ-45** (`T568A/B`, IEEE 802.3), **Fibra Óptica** (luz, imune a interferência eletromagnética) e **Wi-Fi** (IEEE 802.11).
* **TCP/IP:** **TCP** (orientado à conexão, confiável) vs. **UDP** (rápido, sem confirmação); **IPv4** (32 bits) vs. **IPv6** (128 bits).
* **Portas:** `FTP` (20/21), `SSH` (22), `Telnet` (23), `SMTP` (25/587), `DNS` (53), `DHCP` (67/68), `HTTP` (80), `HTTPS` (443); `ARP` (IP $\rightarrow$ MAC) e `ICMP` (`ping`).

---

## 8. Segurança da Informação, Malwares e Backup

### 8.1 Pilares da Segurança (CIDAI)

* **Confidencialidade** (sigilo), **Integridade** (não alteração indevida), **Disponibilidade** (acesso contínuo), **Autenticidade** (identidade real) e **Irretratabilidade** (não repúdio).

### 8.2 Tipos de Malwares e Golpes

* **Ransomware:** Sequestro digital; bloqueia o acesso aos arquivos ou ao sistema (geralmente por criptografia) e exige pagamento de resgate para liberar a chave.
* **Phishing:** Técnica de engenharia social (golpe) com e-mails, páginas ou mensagens falsas idênticas às de instituições reais para roubar senhas e dados bancários. (*Vishing* = golpe por voz/telefone; *Hoax* = boato).
* **Spyware:** Programa espião oculto que coleta informações de uso, sites visitados, senhas e hábitos de navegação sem consentimento (ex.: **Keylogger** captura teclas; **Stalkerware** monitora celulares).
* **Adware:** Exibe anúncios e propagandas indesejadas em excesso, podendo redirecionar buscas e deixar a navegação lenta.
* **Trojan (Cavalo de Troia):** Disfarça-se de software útil/inofensivo e, ao ser aberto, executa ações maliciosas ou cria porta de entrada para invasores.
* **Worm:** Código autônomo que se espalha sozinho explorando falhas de segurança em redes e sistemas, sem precisar que alguém clique em um executável.
* **Rootkit:** Software avançado que se esconde nas camadas mais profundas do sistema operacional para mascarar a presença de outros malwares e impedir sua detecção por antivírus.
* **Cryptojacker (Minerador Oculto):** Programa que consome o processador (CPU/GPU) e a memória do computador em segundo plano para minerar criptomoedas para os invasores.
* **Backdoor** (porta dos fundos para retorno remoto) e **Bot / Botnet** (máquinas zumbis usadas em **DoS / DDoS**).

### 8.3 Defesa, Criptografia e Backup

* **Controles:** **Segurança Física** (biometria, catracas) vs. **Lógica** (**Firewall**, criptografia, **Zero Trust**, **2FA**, **patches**).
* **Criptografia:** **Simétrica** (1 chave compartilhada) vs. **Assimétrica** (chave pública + chave privada, base da **Assinatura Digital** e do **Certificado Digital** emitido por Autoridade Certificadora).
* **Backup:** **Completo** (copia tudo), **Diferencial** (alterações desde o último completo) e **Incremental** (alterações desde o último backup).