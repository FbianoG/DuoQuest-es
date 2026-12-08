# Guia de Estudos — Noções de Informática (SELECON)

Este material teórico foi estruturado seguindo exatamente a divisão temática e a sequência das **320 questões inéditas** do simulado (`IDs 9500001` a `9500320`), reunindo as regras, diferenças entre softwares, atalhos, funções e conceitos essenciais cobrados pela banca SELECON.

---

## Sumário
1. [Hardware, Memórias e Periféricos (Questões 01 a 40)](#1-hardware-memórias-e-periféricos-questões-01-a-40)
2. [Sistemas Operacionais — Windows e Linux (Questões 41 a 90)](#2-sistemas-operacionais--windows-e-linux-questões-41-a-90)
3. [Editores de Texto — Word e LibreOffice Writer (Questões 91 a 140)](#3-editores-de-texto--word-e-libreoffice-writer-questões-91-a-140)
4. [Planilhas Eletrônicas — Excel e LibreOffice Calc (Questões 141 a 190)](#4-planilhas-eletrônicas--excel-e-libreoffice-calc-questões-141-a-190)
5. [Apresentações — PowerPoint e LibreOffice Impress (Questões 191 a 214)](#5-apresentações--powerpoint-e-libreoffice-impress-questões-191-a-214)
6. [Internet, Navegadores, E-mail e Nuvem (Questões 215 a 254)](#6-internet-navegadores-e-mail-e-nuvem-questões-215-a-254)
7. [Redes de Computadores e Arquitetura TCP/IP (Questões 255 a 284)](#7-redes-de-computadores-e-arquitetura-tcpip-questões-255-a-284)
8. [Segurança da Informação, Malwares e Backup (Questões 285 a 320)](#8-segurança-da-informação-malwares-e-backup-questões-285-a-320)

---

## 1. Hardware, Memórias e Periféricos (Questões 01 a 40)

### 1.1 Conceitos Fundamentais e Processamento
* **Hardware:** Parte física do computador (placas, processador, memórias, discos, periféricos e cabos).
* **Software:** Parte lógica (programas, sistemas operacionais, aplicativos e instruções).
* **Firmware:** Conjunto de instruções operacionais gravadas diretamente em chips de memória não volátil no hardware (ex.: BIOS/UEFI da placa-mãe, software interno de roteadores e impressoras).
* **Processamento em Tempo Real vs. em Lote (Batch):**
  * **Tempo Real:** Processa os dados imediatamente (em milissegundos) à medida que são gerados (ex.: detecção instantânea de fraudes bancárias, controle aéreo).
  * **Em Lote (Batch):** Acumula transações durante um período para processá-las juntas posteriormente (ex.: fechamento de folha de pagamento, compensação noturna).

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

### 1.3 Hierarquia de Memórias e Armazenamento

| Memória / Mídia | Volatilidade | Características Principais |
| :--- | :---: | :--- |
| **Registradores** | Volátil | Dentro da CPU; maior velocidade e menor capacidade. |
| **Memória Cache (SRAM)** | Volátil | Na CPU ou próxima a ela; armazena instruções/dados mais acessados para acelerar o desempenho. |
| **Memória RAM (DRAM)** | Volátil | Memória principal de trabalho; perde tudo ao desligar a energia. |
| **Memória ROM** | Não Volátil | Somente leitura (gravada de fábrica); guarda rotinas básicas de inicialização (BIOS/UEFI). |
| **SSD (Solid State Drive)** | Não Volátil | Chips de **memória flash**, sem partes móveis mecânicas; silencioso, econômico e muito mais rápido que o HDD. |
| **HDD (Disco Rígido)** | Não Volátil | Pratos magnéticos giratórios + braço mecânico. **Tempo de busca (seek):** deslocamento do braço até a trilha. **Tempo de latência:** giro do prato até o setor passar sob a cabeça de leitura. |
| **Pendrive / Cartão SD** | Não Volátil | Armazenamento portátil baseado em **memória flash**. |

> **Atenção:** Entre os SSDs, os modelos **NVMe** conectados ao barramento **PCI Express (PCIe)** atingem taxas de transferência muito superiores aos SSDs conectados via interface **SATA**. Já a **formatação** prepara a unidade criando um sistema de arquivos (NTFS, FAT32, ext4) para organizar os dados.

### 1.4 Periféricos e Conectores
* **Somente Entrada:** Teclado, mouse, scanner (digitaliza papel), microfone, webcam.
* **Somente Saída:** Monitor comum (não tátil), impressora comum (laser, jato de tinta, térmica), caixa de som, **plotter** (imprime plantas e grandes formatos).
* **Híbridos (Entrada e Saída):** Impressora multifuncional, tela sensível ao toque (*touchscreen*), pendrive, HD externo.
* **Conectores e Cabos:**
  * **HDMI:** Transmite **simultaneamente áudio e vídeo digitais** de alta definição.
  * **SATA:** Cabo interno da placa-mãe para conectar HDDs e SSDs.
  * **PS/2:** Conector circular legado de 6 pinos (verde = mouse; roxo = teclado).
  * **P2 (3,5 mm):** Conector analógico de áudio para fones de ouvido e microfones.
  * **RJ-45:** Conector de rede Ethernet (cabo par trançado UTP) — *não* é equipamento multimídia audiovisual.
* **Tecnologia Assistiva (Galvão Filho e Damasceno):** A **colmeia acrílica** colocada sobre o teclado para auxiliar pessoas com dificuldades motoras classifica-se como **adaptação de hardware**.

### 1.5 Unidades de Medida de Informação
* **Bit:** Menor unidade digital (`0` ou `1`).
* **1 Byte** = `8 bits`.
* **Escala Crescente:** `Byte` $\rightarrow$ `KB` (Kilobyte) $\rightarrow$ `MB` (Megabyte) $\rightarrow$ `GB` (Gigabyte) $\rightarrow$ `TB` (Terabyte). Cada degrau multiplica por $1.024$ (binário) ou $1.000$ (decimal). Logo, $2\text{ GB}$ ($\approx 2.048\text{ MB}$) é maior que $500\text{ MB}$.

---

## 2. Sistemas Operacionais — Windows e Linux (Questões 41 a 90)

### 2.1 Atalhos Essenciais do Microsoft Windows (10 e 11)

| Atalho | Função no Windows |
| :--- | :--- |
| `Win + D` | Mostra ou oculta rapidamente a **Área de Trabalho** |
| `Win + E` | Abre o **Explorador de Arquivos** |
| `Win + L` | **Bloqueia** imediatamente a sessão do computador |
| `Win + T` | Percorre os ícones fixados na **Barra de Tarefas** |
| `Win + U` | Abre as configurações de **Acessibilidade** |
| `Ctrl + Esc` | Abre o **Menu Iniciar** (alternativa à tecla Windows) |
| `Ctrl + Shift + Esc` | Abre diretamente o **Gerenciador de Tarefas** |
| `Alt + Tab` | Alterna entre janelas e programas abertos |
| `Alt + F4` | Fecha a janela ou o aplicativo ativo |
| `F2` | Renomeia o arquivo ou pasta selecionado |
| `Shift + Delete` | Exclui permanentemente sem enviar para a Lixeira |
| `Ctrl + C` / `Ctrl + X` / `Ctrl + V` | Copiar / Recortar / Colar |
| `Ctrl + A` | Seleciona todos os itens da janela/pasta no Explorador |
| `PrtSc` / `Alt + PrtSc` | Captura a tela inteira / Captura apenas a janela ativa |

### 2.2 Recursos, Arquivos e Segurança no Windows
* **Aero Snap vs. Aero Shake:**
  * **Aero Snap:** Encaixa e redimensiona janelas automaticamente ao arrastá-las para as bordas/cantos da tela.
  * **Aero Shake:** Agitar a barra de título de uma janela com o mouse minimiza todas as outras janelas abertas.
* **Nomes de Arquivos e Pastas:**
  * **9 caracteres proibidos:** `\ / : * ? " < > |`
  * **Permitidos:** Letras maiúsculas/minúsculas, números, espaços, hífen (`-`) e underline (`_`), inclusive repetidos.
  * **Extensão de arquivo:** Identifica o formato do arquivo e qual programa deve abri-lo (ex.: `.docx`, `.xlsx`, `.pdf`).
* **Lixeira:** Arquivos excluídos de discos rígidos locais vão para a Lixeira (exceto com `Shift + Delete`). Arquivos excluídos de **pendrives (unidades removíveis)** ou **unidades de rede** são apagados **diretamente**, sem passar pela Lixeira.
* **Sistema de Arquivos NTFS:** Suporta arquivos grandes ($> 4\text{ GB}$), criptografia nativa (**BitLocker** / EFS) e permissões avançadas de acesso (**ACLs** na aba Segurança: *Controle Total, Modificar, Leitura e Execução, Leitura, Gravação*).
* **Ferramentas Nativas:**
  * **Microsoft Defender:** Antivírus nativo integrado ao Windows 10 e 11.
  * **Hyper-V:** Recurso nativo de virtualização (criação de máquinas virtuais) nas edições Pro e Enterprise.
  * **Bloco de Notas:** Editor de texto simples (`.txt`).
  * **Paint:** Editor básico de imagens e desenhos.
  * **Cortana:** Assistente virtual integrada ao Windows 10.
  * **Alterar Idioma/Teclado:** `Menu Iniciar > Configurações > Hora e Idioma`.
* **Gerência de Memória Virtual:** Utiliza espaço em disco (HDD/SSD) como extensão da RAM, dividindo processos por **paginação** (blocos de **tamanho fixo** — páginas e quadros) ou **segmentação** (blocos de **tamanho variável**).

### 2.3 Sistema Operacional Linux (Ubuntu e Terminal)
* **Licenciamento:** Distribuído sob licença de **Software Livre (GPL)**, garantindo liberdade para executar, estudar, modificar e redistribuir o código-fonte.
* **Hierarquia de Diretórios (sem letras `C:\`):**
  * `/` — Diretório raiz único de toda a árvore do sistema.
  * `/home` — Diretório pessoal dos usuários comuns e seus arquivos particulares.
  * `/etc` — Arquivos globais de configuração do sistema e serviços.
  * `/dev` — Arquivos especiais que representam dispositivos de hardware (discos, terminais, portas).
* **Comandos Básicos do Terminal:**
  * `ls` — Lista arquivos e diretórios do diretório atual.
  * `pwd` — Exibe o caminho completo do diretório atual (*Print Working Directory*).
  * `touch` — Cria um arquivo vazio ou atualiza o carimbo de data/hora de modificação.
  * `cp` — Copia arquivos ou diretórios.
  * `mv` — **Move** ou **renomeia** arquivos e diretórios.
  * `rm` — Remove (apaga) arquivos ou diretórios.
  * `chmod` — Altera **permissões** de acesso (leitura, escrita, execução).
  * `chown` — Altera o **proprietário (dono)** e o grupo do arquivo.
  * `passwd` — Cria ou altera a senha da conta de usuário.
  * `df` — Exibe o espaço livre e utilizado nos sistemas de arquivos montados.
* **Ubuntu Gnome Disks (Discos):** Utilitário gráfico nativo do Ubuntu para visualizar, particionar e formatar unidades de armazenamento.

---

## 3. Editores de Texto — Word e LibreOffice Writer (Questões 91 a 140)

### 3.1 Tabela Comparativa de Atalhos (Pegadinha Clássica SELECON)

| Ação | Microsoft Word (PT-BR) | LibreOffice Writer (PT-BR) |
| :--- | :---: | :---: |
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
| **Localizar e Substituir** | `Ctrl + U` | `Ctrl + H` |
| **Imprimir** | `Ctrl + P` | `Ctrl + P` |
| **Desfazer / Refazer** | `Ctrl + Z` / `Ctrl + Y` | `Ctrl + Z` / `Ctrl + Y` |

### 3.2 Outros Atalhos Importantes do Word
* `F7`: Verificação de ortografia e gramática.
* `Shift + F3`: Alternar entre MAIÚSCULAS, minúsculas e Primeira Letra Maiúscula.
* `Ctrl + Shift + 8`: Mostrar/ocultar marcas de parágrafo e formatação invisível (`¶`).
* `Ctrl + Shift + +`: **Sobrescrito** (ex.: $m^2$, $x^3$).
* `Ctrl + =`: **Subscrito** (ex.: $H_2O$).
* `Alt + X`: Converte código hexadecimal Unicode/ASCII no caractere correspondente.
* `Ctrl + Enter`: Insere uma **quebra de página** manual.
* `Backspace` vs. `Delete`: **Backspace** apaga à esquerda do cursor; **Delete** apaga à direita do cursor.
* `Tab` na última célula de uma tabela: Insere automaticamente uma **nova linha** ao final da tabela.

### 3.3 Guias e Recursos do Word e Writer
* **Guia Página Inicial:** Fonte, Parágrafo (alinhamentos, recuos, espaçamento entre linhas `Ctrl + 1` simples, `Ctrl + 5` 1,5 e `Ctrl + 2` duplo), Estilos (base para o sumário automático) e **Pincel de Formatação** (copia apenas a formatação, sem alterar o texto).
* **Guia Inserir:** Tabelas, Imagens, **WordArt** (no Writer chama-se **FontWork**), **Caixa de Texto**, Cabeçalho, Rodapé e Número de Página.
* **Guia Design:** Temas, Marca d'Água, Cor da Página e Bordas da Página.
* **Guia Layout (ou Layout da Página):** Margens, **Orientação** (nomes oficiais: **Retrato** e **Paisagem**), Tamanho, **Colunas** e **Hifenização**.
* **Guia Referências:** **Sumário automático** (gerado a partir dos Estilos de Título), **Notas de Rodapé** e Notas de Fim.
* **Guia Correspondências:** Criação e gerenciamento de **Mala Direta**, envelopes e etiquetas.
* **Guia Revisão:** Ortografia e Gramática (`F7`), **Comentários** e **Controlar Alterações**.
* **Guia Exibição:** Modos *Modo de Leitura*, *Layout de Impressão* (padrão) e *Layout da Web*.
* **Salvamento Automático e Proteção:** Arquivos no OneDrive/SharePoint têm salvamento contínuo; documentos locais podem ser protegidos com senha em `Arquivo > Informações > Proteger Documento`.
* **Extensões Padrão:** Word = **`.docx`** | LibreOffice Writer = **`.odt`** (possui botão nativo na barra padrão para **Exportar diretamente como PDF** e *Alternar visualização de impressão*).

---

## 4. Planilhas Eletrônicas — Excel e LibreOffice Calc (Questões 141 a 190)

### 4.1 Estrutura Básica, Operadores e Precedência
* **Tipos básicos de dados:** Texto, número, data e hora. Toda fórmula inicia obrigatoriamente com `=`.
* **Operadores de Referência:**
  * **Ponto e vírgula (`;`):** Separa células/argumentos individuais (`=SOMA(A2;A7)` soma apenas A2 e A7).
  * **Dois-pontos (`:`):** Indica **intervalo contínuo** (`=SOMA(A2:A7)` soma A2, A3, A4, A5, A6 e A7).
* **Concatenação:** Operador `&` une textos (`=A1&" "&B1`).
* **Precedência Matemática:**
  1. Parênteses `( )`
  2. Potenciação `^`
  3. Multiplicação `*` e Divisão `/` (da esquerda para a direita)
  4. Adição `+` e Subtração `-` (da esquerda para a direita)
  * *Exemplo:* `=8+16/2^2` $\rightarrow$ $2^2 = 4$ $\rightarrow$ $16/4 = 4$ $\rightarrow$ $8+4 = 12$.
* **Referência entre Planilhas (Diferença Excel x Calc):**
  * **Microsoft Excel:** Usa ponto de exclamação (`!`) $\rightarrow$ `=Plan1!E3`
  * **LibreOffice Calc:** Usa ponto final (`.`) $\rightarrow$ `=Plan1.E3`

### 4.2 Referências Relativa, Absoluta e Mista (`$`)
* **Relativa (`A1`):** Ajusta coluna e linha ao copiar/arrastar a fórmula.
* **Absoluta (`$D$10`):** Trava tanto a coluna quanto a linha (não muda ao copiar).
* **Mista (`$B4` ou `D$9`):** Trava apenas o elemento precedido pelo cifrão (`$`).
  * *Exemplo clássico:* Copiar `=MED($B4:D$9)` de `B2` para `C5` (+1 coluna, +3 linhas) resulta em `=MED($B7:E$9)`.

### 4.3 Principais Funções em Português

| Função | Sintaxe e Finalidade |
| :--- | :--- |
| **SOMA** | `=SOMA(A1:A10)` — Soma os valores do intervalo. |
| **MÉDIA** | `=MÉDIA(A1:A10)` — Calcula a média aritmética simples. |
| **MED** | `=MED(A1:A10)` — Calcula a **mediana** (valor central ordenado). |
| **MOD** | `=MOD(15;4)` — Retorna o **resto da divisão** (neste caso, `3`). |
| **MULT** | `=MULT(A1;B1)` — Multiplica os valores informados. |
| **MÁXIMO / MÍNIMO** | `=MÁXIMO(A1:A10)` / `=MÍNIMO(A1:A10)` — Maior e menor valor do intervalo. |
| **MAIOR / MENOR** | `=MAIOR(A1:A10;1)` / `=MENOR(A1:A10;2)` — Retorna o $k$-ésimo maior ou menor valor (**exige 2 argumentos**). |
| **SE** | `=SE(teste;se_verdadeiro;se_falso)` — Teste lógico condicional (pode ser aninhado). |
| **SOMASE** | `=SOMASE(intervalo_critério;critério;intervalo_soma)` — Soma condicional. |
| **CONT.SE** | `=CONT.SE(intervalo;critério)` — Conta células que atendem a um critério. |
| **CONT.NÚM** | `=CONT.NÚM(A1:A10)` — Conta apenas células com **números** (e datas). |
| **CONT.VALORES** | `=CONT.VALORES(A1:A10)` — Conta todas as células **não vazias** (números, textos, etc.). |
| **PROCV / PROCH** | `PROCV` = Pesquisa **Vertical** (colunas); `PROCH` = Pesquisa **Horizontal** (linhas). |
| **HOJE / AGORA** | `=HOJE()` retorna **somente a data atual**; `=AGORA()` retorna **data e hora atuais**. |
| **ARRUMAR** | Remove espaços extras do texto, deixando apenas espaços simples entre palavras. |
| **EXATO** | Compara dois textos verificando se são idênticos (diferencia maiúsculas de minúsculas). |

### 4.4 Ferramentas, Atalhos e Mensagens de Erro
* **Atalhos:** `F2` edita a célula ativa; `Shift + F3` abre a janela *Inserir Função*.
* **Recursos de Planilha:**
  * **Congelar Painéis (guia Exibição):** Mantém linhas superiores ou colunas à esquerda fixas durante a rolagem.
  * **Classificar e Filtro (guia Dados):** O filtro apenas oculta temporariamente linhas fora do critério, sem apagá-las.
  * **Validação de Dados (guia Dados):** Restringe o tipo ou faixa de valores que podem ser digitados em uma célula.
  * **Formatação Condicional (guia Página Inicial):** Altera cores/estilos da célula dinamicamente conforme regras.
  * **Mesclar e Centralizar / Quebrar Texto Automaticamente (guia Página Inicial):** Une células ou exibe textos longos em várias linhas na mesma célula sem apagar conteúdo.
  * **Tabela Dinâmica (guia Inserir):** Resume e cruza grandes volumes de dados interativamente.
  * **Proteger Planilha (guia Revisão):** Bloqueia células contra edições não autorizadas.
* **Códigos de Erro:**
  * `#DIV/0!`: Tentativa de divisão por zero ou célula vazia.
  * `#NOME?`: Nome de função digitado incorretamente.
  * `####`: Não é erro de fórmula — apenas a **largura da coluna é insuficiente** para exibir o número ou data formatada.
* **Extensões Padrão:** Excel = **`.xlsx`** | LibreOffice Calc = **`.ods`**.

---

## 5. Apresentações — PowerPoint e LibreOffice Impress (Questões 191 a 214)

### 5.1 Guias e Funcionalidades Principais
* **Guia Design:** Formatação de **plano de fundo** (*Formatar Tela de Fundo*), Temas e **Tamanho do Slide** (16:9 ou 4:3).
* **Guia Exibição:**
  * **Slide Mestre:** Define o padrão visual global (fontes, cores, logotipos e layouts) aplicado a todos os slides.
  * **Classificação de Slides:** Exibe miniaturas de todos os slides para facilitar a reordenação.
* **Guia Transições vs. Guia Animações:**
  * **Transições:** Efeitos na **passagem de um slide para outro** (ex.: *Panorâmica, Queda, Esmaecer, Empurrão*).
  * **Animações:** Efeitos aplicados aos **objetos internos** de um slide (textos, imagens, formas).
* **Guia Inserir:** **SmartArt** (diagramas e organogramas), imagens, formas, áudio e vídeo.
* **Guia Revisão:** Ortografia (`F7`) e Comentários.
* **Painel de Anotações:** Notas visíveis apenas para o palestrante no *Modo de Exibição do Apresentador*.
* **Ocultar Slide:** Mantém o slide no arquivo editável, mas pula sua exibição na apresentação.

### 5.2 Atalhos e Extensões
* `F5`: Inicia a apresentação em tela cheia a partir do **primeiro slide**.
* `Shift + F5`: Inicia a apresentação a partir do **slide atual**.
* `Esc`: Encerra a apresentação em tela cheia e retorna à edição.
* `B` / `W`: Durante a projeção, deixa a tela temporariamente **preta** (*Black*) ou **branca** (*White*).
* `Ctrl + D`: Duplica o slide ou objeto selecionado.
* `Shift + Enter`: Insere quebra de linha simples dentro da caixa de texto sem criar novo marcador de tópico.
* `Ctrl + A` / `Ctrl + T`: No PowerPoint em português, `Ctrl + A` abre apresentação existente e `Ctrl + T` seleciona tudo.
* **Exportação:** Exporta diretamente para **`.pdf`** pelo menu Arquivo.
* **Extensões Padrão:** PowerPoint = **`.pptx`** | LibreOffice Impress = **`.odp`**.

---

## 6. Internet, Navegadores, E-mail e Nuvem (Questões 215 a 254)

### 6.1 Conceitos Web e Navegadores (Browsers)
* **Navegadores (Browsers):** Aplicativos que interpretam páginas web (HTML), como **Google Chrome**, **Microsoft Edge**, **Mozilla Firefox**, Safari e Opera.
* **Mecanismos de Busca:** Sites que indexam e localizam páginas por palavras-chave, como **Google**, **Bing** e **Yahoo!**.
* **URL e Hierarquia de Domínios:**
  * Exemplo: `www.company.com.fr` (lê-se da direita para a esquerda):
    * `fr` $\rightarrow$ Domínio de topo (TLD) de país.
    * `com` $\rightarrow$ Domínio de segundo nível (**2LD**).
    * `company` $\rightarrow$ Domínio de terceiro nível (3LD).
* **Download vs. Upload:** **Download** = baixar da rede para o dispositivo; **Upload** = enviar do dispositivo para a rede.
* **Cookies vs. Cache:**
  * **Cookies:** Pequenos arquivos de texto que guardam preferências e sessões de login.
  * **Cache:** Cópias temporárias de imagens e arquivos estáticos para acelerar o carregamento futuro.
* **HTTPS:** HTTP com camada de criptografia **TLS/SSL** para proteger dados trafegados.
* **Streaming:** Reprodução contínua de áudio/vídeo em tempo real sem precisar concluir o download completo antes.

### 6.2 Atalhos dos Navegadores (Chrome / Edge)
* `F11`: Ativa/desativa o modo **Tela Cheia**.
* `Ctrl + Shift + N`: Abre nova **janela anônima** / InPrivate (no Firefox é `Ctrl + Shift + P`).
* `Ctrl + N`: Abre nova janela normal.
* `Ctrl + W`: Fecha a guia (aba) atual.
* `Ctrl + H`: Abre o **Histórico** de navegação.
* `Ctrl + J`: Abre a aba de **Downloads**.
* `Ctrl + D`: Adiciona a página atual aos **Favoritos**.
* `Ctrl + F`: Abre a barra de localização de texto na página.
* `Ctrl + P`: Imprime a página atual.
* `Ctrl + Shift + Del`: Abre diretamente a janela para **limpar dados de navegação**.

### 6.3 Correio Eletrônico (E-mail)
* **Formato válido:** Exige o caractere `@` (ex.: `usuario@dominio.gov.br`).
* **Campos de Destinatários:**
  * **Para:** Destinatário(s) principal(is).
  * **Cc (Cópia):** Recebem cópia com endereços visíveis a todos.
  * **Cco (Cópia Oculta / Bcc):** Recebem cópia sem que os demais destinatários vejam seus endereços (e não recebem respostas de *Responder a todos*).
* **Pastas Padrão:** **Entrada** (mensagens recebidas) e **Spam / Lixo Eletrônico** (mensagens não solicitadas em massa).
* **Protocolos de E-mail:**
  * **SMTP:** Envio (saída) de mensagens.
  * **POP3:** Recebimento (tradicionalmente baixa e remove do servidor).
  * **IMAP:** Recebimento e sincronização mantendo as mensagens organizadas no servidor.

### 6.4 Computação em Nuvem, Videoconferência, AVA e Redes Sociais
* **Computação em Nuvem:** Armazenamento e execução de serviços em servidores remotos acessíveis pela internet (ex.: **Google Drive**, OneDrive, Dropbox; suíte colaborativa **Google Workspace**).
* **Google Meet:** Videoconferência via navegador/app; permite compartilhar tela, ativar legendas (`Shift + C`), gravar reuniões salvando no Google Drive e suporta até **100 participantes** em contas pessoais gratuitas.
* **Microsoft Teams:** Plataforma de comunicação corporativa/educacional onde se ingressa em reuniões por link de convite.
* **Moodle:** **Ambiente Virtual de Aprendizagem (AVA)** gratuito e de código aberto.
* **Redes Sociais:** **LinkedIn** (networking profissional e negócios) e **TikTok** (vídeos curtos).

---

## 7. Redes de Computadores e Arquitetura TCP/IP (Questões 255 a 284)

### 7.1 Classificação e Redes Privadas
* **Por Abrangência Geográfica:**
  * **PAN:** Rede pessoal de curtíssima distância (Bluetooth, fone sem fio).
  * **LAN:** Rede local restrita a um prédio, casa ou escritório.
  * **MAN:** Rede metropolitana (interliga unidades na mesma cidade).
  * **WAN:** Rede de longa distância (países e continentes; a Internet é a maior WAN).
* **Intranet, Extranet e VPN:**
  * **Intranet:** Rede privada interna restrita aos colaboradores/usuários autorizados da instituição.
  * **Extranet:** Extensão controlada da intranet para parceiros, fornecedores ou clientes externos mediante autenticação.
  * **VPN (Rede Privada Virtual):** Cria um **túnel criptografado seguro** sobre uma rede pública (internet).

### 7.2 Topologias, Equipamentos e Meios Físicos
* **Topologia Estrela:** Todos os dispositivos conectam-se a um ponto central (switch/hub). Se **um cabo** romper, apenas aquele computador perde conexão; se o **concentrador central** falhar, toda a rede para.
* **Topologia Barramento:** Todos os computadores compartilham um único cabo principal.
* **Equipamentos de Rede:**
  * **Hub:** Repete sinais para todas as portas indistintamente (*broadcast*), gerando colisões.
  * **Switch (Comutador):** Encaminha quadros diretamente apenas à porta de destino usando o **endereço MAC**.
  * **Roteador:** Interliga redes distintas e encaminha pacotes com base em **endereços IP**.
* **Cabeamento e Padrões:**
  * **Cabo UTP (Par Trançado) + Conector RJ-45 (8 pinos):** Padrões de crimpagem **T568A** e **T568B** (pares 1-2 e 3-6 usados em Fast Ethernet). Padrão Ethernet cabeado: **IEEE 802.3**.
  * **Fibra Óptica:** Transmite pulsos de **luz**; é **imune a interferências eletromagnéticas** e atinge altíssimas velocidades e distâncias.
  * **Wi-Fi:** Rede sem fio padronizada pela norma **IEEE 802.11**.

### 7.3 Arquitetura TCP/IP, Endereçamento e Portas
* **TCP vs. UDP (Camada de Transporte):**
  * **TCP:** Orientado à conexão, confiável, garante entrega ordenada e retransmite pacotes perdidos.
  * **UDP:** Não orientado à conexão, sem garantia de entrega, porém mais rápido (ideal para streaming, VoIP e jogos).
* **IPv4 vs. IPv6:**
  * **IPv4:** **32 bits** (4 octetos decimais, ex.: `192.168.1.13`). Com máscara `255.255.255.0`, os 3 primeiros octetos definem a rede (`192.168.1`) e o último identifica o host.
  * **IPv6:** **128 bits** (grupos hexadecimais), criado para resolver o esgotamento do IPv4.

| Protocolo | Porta(s) | Função Principal |
| :--- | :---: | :--- |
| **FTP** | `20` e `21` | Transferência de arquivos entre cliente e servidor |
| **SSH** | `22` | Acesso remoto de terminal **seguro e criptografado** |
| **Telnet** | `23` | Acesso remoto de terminal **inseguro** (texto puro) |
| **SMTP** | `25` / `587` | Envio de correio eletrônico |
| **DNS** | `53` | Traduz nomes de domínio (URLs) em endereços IP |
| **DHCP** | `67` / `68` | Atribui **endereços IP dinâmicos** automaticamente na rede |
| **HTTP** | `80` | Navegação web sem criptografia |
| **HTTPS** | `443` | Navegação web segura com criptografia TLS/SSL |
| **ARP** | — | Resolve/descobre o **endereço físico (MAC)** a partir de um IP na LAN |
| **ICMP** | — | Diagnóstico de rede e controle de erros (base do comando `ping`) |

---

## 8. Segurança da Informação, Malwares e Backup (Questões 285 a 320)

### 8.1 Pilares da Segurança da Informação (CIDAI)
1. **Confidencialidade:** Garante o sigilo — acesso restrito apenas a pessoas autorizadas.
2. **Integridade:** Garante que a informação não seja alterada ou corrompida sem autorização.
3. **Disponibilidade:** Garante que sistemas e dados estejam acessíveis sempre que necessários.
4. **Autenticidade:** Comprova a identidade real do emissor ou usuário.
5. **Irretratabilidade (Não Repúdio):** Impede que o autor negue a autoria de uma mensagem ou transação assinada.

### 8.2 Códigos Maliciosos (Malwares)
* **Ransomware:** Bloqueia o acesso aos dados ou ao sistema (geralmente via **criptografia**) e exige pagamento de resgate (muitas vezes em criptomoedas).
* **Worm:** Programa autônomo que se **autorreplica automaticamente pelas redes** explorando vulnerabilidades, sem precisar de arquivo hospedeiro nem interação do usuário.
* **Trojan (Cavalo de Troia):** Disfarça-se de programa legítimo/útil, mas executa ações maliciosas ocultas (ex.: *Trojan Clicker* redireciona cliques/anúncios; *Trojan Downloader* baixa outras pragas).
* **Spyware:** Programa espião que monitora atividades do usuário:
  * **Keylogger:** Captura e registra as teclas digitadas.
  * **Stalkerware:** Monitora ocultamente localização, mensagens e atividades em smartphones e computadores.
* **Backdoor:** Abre uma "porta dos fundos" para permitir o retorno e acesso remoto oculto do invasor.
* **Adware:** Exibe anúncios e propagandas indesejadas de forma invasiva.
* **Bot e Botnet:** **Bot** permite controle remoto da máquina infectada ("zumbi"); **Botnet** é a rede formada por milhares de bots usados em ataques DDoS e disparo de spam.

### 8.3 Golpes, Ataques e Mecanismos de Defesa
* **Engenharia Social:** Manipulação psicológica de pessoas para obter dados confidenciais ou induzir erros.
  * **Phishing:** E-mails, sites ou mensagens falsas imitando instituições legítimas para roubar senhas e dados.
  * **Vishing:** Golpe aplicado por **chamadas telefônicas ou mensagens de voz** (inclusive com voz sintetizada por IA).
  * **Hoax:** Boato ou notícia falsa disseminada na internet.
* **DoS / DDoS:** Ataques de Negação de Serviço (e Negação de Serviço Distribuída) que sobrecarregam servidores para comprometer a **disponibilidade**.
* **Controles Físicos vs. Lógicos:**
  * **Segurança Física:** Leitores biométricos, catracas eletrônicas, salas-cofre e câmeras.
  * **Segurança Lógica:** **Firewall** (filtra tráfego de rede com base em regras), antivírus, criptografia e senhas.
* **Arquitetura Zero Trust (Confiança Zero):** Nunca presume confiança implícita mesmo dentro da rede interna, exigindo autenticação e verificação contínua.
* **Criptografia, Assinatura Digital e Certificado Digital:**
  * **Criptografia Simétrica:** Usa a **mesma chave secreta** para cifrar e decifrar.
  * **Criptografia Assimétrica:** Usa um **par de chaves** (chave pública e chave privada).
  * **Assinatura Digital:** Usa criptografia assimétrica (assinada com a chave privada do autor e conferida com sua chave pública) garantindo **autenticidade, integridade e irretratabilidade**.
  * **Certificado Digital:** Documento eletrônico emitido e assinado por uma **Autoridade Certificadora (AC)** credenciada (como na ICP-Brasil) que vincula uma identidade à sua chave pública.
* **Boas Práticas:** **Autenticação em Dois Fatores (2FA)**, atualizações periódicas (**patches** de segurança) e **Spam** (envio em massa de e-mails não solicitados).

### 8.4 Tipos de Backup (Cópias de Segurança)

| Tipo de Backup | O que Copia | Características na Restauração |
| :--- | :--- | :--- |
| **Completo (Normal)** | **Todos** os arquivos selecionados (e desmarca o atributo de modificado). | Restauração mais rápida (basta este backup), mas é o mais lento e ocupa mais espaço. |
| **Diferencial** | Todos os arquivos criados ou alterados **desde o último backup completo** (não desmarca o atributo). | Para restaurar, exige apenas o **último Completo + o último Diferencial**. |
| **Incremental** | Apenas os arquivos criados ou alterados **desde o último backup** (completo ou incremental). | Gravação mais rápida e econômica, porém exige o **último Completo + todos os Incrementais** na sequência para restaurar. |

> **Regra de Ouro:** Mantenha sempre múltiplas cópias em mídias diferentes e ao menos uma cópia isolada fora do local físico principal (como na nuvem) para sobreviver a incêndios, furtos ou ataques de *ransomware*.