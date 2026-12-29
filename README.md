# DIO_AWS_SECURITY-Ransomware-Keylogger

# 🛡️ Laboratório de Malware com Python
### Estudo prático de Ransomware e Keylogger | DIOME

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Security](https://img.shields.io/badge/Área-Cibersegurança-red)
![Status](https://img.shields.io/badge/Status-Concluído-success)
![Education](https://img.shields.io/badge/Finalidade-Educacional-informational)

## 📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um desafio prático proposto pela **DIOME**, com o objetivo de compreender o funcionamento de dois tipos de malware: **Ransomware e Keylogger**, utilizando a linguagem de programação Python.

Ao longo das atividades, foram desenvolvidos experimentos em ambiente controlado, permitindo explorar conceitos relacionados com criptografia, manipulação de ficheiros, captura de eventos de teclado e comportamento de ameaças digitais.

Além da implementação prática, o desafio proporcionou uma oportunidade de compreender os riscos associados a estas ameaças e estudar mecanismos de prevenção, deteção e proteção.

**Importante:** Este trabalho possui finalidade exclusivamente educacional e foi desenvolvido para fins de estudo e compreensão de conceitos de segurança da informação.

---

## Objetivos do desafio

- Compreender o funcionamento de um ransomware.
- Estudar os mecanismos de criptografia utilizados para tornar ficheiros inacessíveis.
- Compreender o funcionamento de um keylogger.
- Explorar bibliotecas Python relacionadas com criptografia e eventos de teclado.
- Identificar possíveis vulnerabilidades e comportamentos associados a malwares.
- Analisar dificuldades técnicas durante a execução dos programas.
- Conhecer estratégias de prevenção e defesa contra ameaças digitais.
- Desenvolver competências de programação, debugging e documentação técnica.

---

## Tecnologias e ferramentas utilizadas

| Tecnologia | Aplicação |
|---|---|
| Python | Desenvolvimento dos experimentos |
| Cryptography | Operações criptográficas |
| Fernet | Criptografia simétrica autenticada |
| Pynput | Estudo de eventos de teclado |
| OS | Manipulação de diretórios e ficheiros |
| Windows | Sistema operativo principal |
| WSL | Ambiente Linux utilizado durante os testes |
| GitHub | Documentação e portfólio |

### Bibliotecas Python

**Cryptography**

Biblioteca utilizada para trabalhar com operações criptográficas. Durante o projeto, foi explorado o mecanismo Fernet, que permite cifrar e autenticar dados.

**Pynput**

Biblioteca explorada para compreender a interação com eventos de teclado e o funcionamento de mecanismos de monitorização de entrada.

**OS**

Módulo nativo do Python utilizado para trabalhar com caminhos, diretórios e operações relacionadas com o sistema de ficheiros.

---

# 1. Projeto Ransomware

## 1.1. Introdução

O primeiro experimento teve como objetivo estudar o funcionamento de um ransomware, um tipo de malware que utiliza mecanismos criptográficos para impedir o acesso normal aos ficheiros de uma vítima.

Num cenário real, os atacantes podem utilizar esse mecanismo para exigir pagamentos em troca da suposta recuperação dos dados.

No laboratório, foi desenvolvido um cenário demonstrativo utilizando ficheiros de teste e a biblioteca Cryptography.

## 1.2. Conceitos estudados

Durante esta atividade, foram explorados os seguintes conceitos:

- Geração de chaves criptográficas.
- Armazenamento de chaves em ficheiros.
- Leitura e escrita de ficheiros em modo binário.
- Criptografia simétrica.
- Utilização do Fernet.
- Percurso de diretórios através do módulo OS.
- Manipulação de caminhos de ficheiros.
- Criação de mensagens demonstrativas.

## 1.3. Etapas do desenvolvimento

### Etapa 1 — Preparação do ambiente

Foi criada uma pasta de laboratório contendo ficheiros fictícios para utilização durante os testes.

Os ficheiros foram organizados num diretório específico para separar os dados utilizados no experimento dos restantes ficheiros do projeto.

### Etapa 2 — Geração da chave criptográfica

Foi utilizada a classe `Fernet` para gerar uma chave criptográfica.

A chave foi posteriormente armazenada num ficheiro com o nome:

`Chave.key`

O objetivo desta etapa foi compreender a importância da geração e preservação de uma chave utilizada num processo criptográfico.

### Etapa 3 — Carregamento da chave

Foi implementada uma função responsável pela leitura da chave previamente armazenada.

Esta etapa permitiu compreender a manipulação de ficheiros binários em Python.

### Etapa 4 — Estudo da criptografia de ficheiros

Foi explorada a leitura e escrita de ficheiros através de Python, juntamente com o mecanismo Fernet.

O experimento permitiu observar como dados originais podem ser transformados em conteúdo cifrado e como a recuperação depende da chave correspondente.

### Etapa 5 — Identificação dos ficheiros de teste

Foi explorado o módulo `os`, especificamente a função `os.walk()`, para compreender como percorrer diretórios e identificar ficheiros existentes.

### Etapa 6 — Criação da mensagem demonstrativa

Foi criado um ficheiro de texto com o nome:

`LEIA ISSO.txt`

O ficheiro continha uma mensagem demonstrativa de resgate, simulando o comportamento de comunicação observado em cenários de ransomware.

## 1.4. Problema encontrado durante os testes

Durante a execução inicial, o programa terminava normalmente e criava os ficheiros auxiliares, nomeadamente:

- `Chave.key`
- `LEIA ISSO.txt`

Entretanto, os ficheiros existentes na pasta de teste permaneciam intactos.

Após uma análise do código, foi identificada uma divergência entre o nome do diretório utilizado no programa e o nome real da pasta criada.

**Nome utilizado no código:**

`teste_file`

**Nome real do diretório:**

`teste_files`

A diferença estava na ausência da letra `s`.

### Solução

A divergência foi corrigida e o caminho passou a corresponder ao diretório existente.

Após essa correção, o programa conseguiu identificar os ficheiros de teste.

### Aprendizado

Este problema demonstrou a importância de verificar os caminhos utilizados nos programas.

Também permitiu compreender que a ausência de erros de execução não garante que todas as operações previstas tenham sido realizadas corretamente.

---

# ⌨️ 2. Projeto Keylogger

## 2.1. Introdução

O segundo experimento teve como objetivo estudar o funcionamento de um keylogger.

Um keylogger é um tipo de software que monitoriza eventos de teclado. Dependendo da sua implementação e dos privilégios disponíveis, pode ser utilizado para recolher informações digitadas pelo utilizador, incluindo dados sensíveis.

Este tipo de ameaça representa um risco significativo para a privacidade e segurança das informações.

Durante o desafio, foram explorados conceitos relacionados com eventos de teclado, bibliotecas Python e manipulação de ficheiros de texto.

## 2.2. Conceitos estudados

- Eventos de teclado.
- Teclas normais e teclas especiais.
- Tratamento de exceções.
- Funções e callbacks.
- Manipulação de ficheiros de texto.
- Bibliotecas externas em Python.
- Diferenças entre ambientes Windows e Linux.

## 2.3. Biblioteca utilizada: Pynput

A biblioteca `pynput` foi utilizada para estudar a interação com eventos de teclado.

Foi possível explorar conceitos como:

- Identificação de teclas.
- Tratamento de diferentes tipos de eventos.
- Diferença entre teclas normais e especiais.
- Funcionamento de listeners.
- Organização de eventos através de funções callback.

## 2.4. Tratamento de teclas especiais

Durante o desenvolvimento, foram estudadas diferentes categorias de teclas, incluindo:

- Shift.
- Ctrl.
- Alt.
- Caps Lock.
- Espaço.
- Enter.
- Tab.
- Backspace.
- Esc.

O objetivo foi compreender que nem todos os eventos de teclado possuem a mesma representação e que o tratamento de exceções pode ser necessário ao trabalhar com diferentes tipos de objetos.

## 2.5. Problema encontrado durante os testes

Durante a execução do programa, foi identificado um comportamento inesperado.

O programa permanecia em execução, mas não apresentava as mensagens de diagnóstico esperadas e não era criado o ficheiro de registo `log.txt`.

Este comportamento levantou a possibilidade de existir um problema na interação entre a biblioteca utilizada e o ambiente de execução.

### Ambiente utilizado

- Sistema operativo principal: Windows.
- Ambiente Linux: WSL.
- Interpretador utilizado: `python3.exe`.
- Biblioteca: `pynput`.

### Investigação realizada

Durante a investigação, foi identificada uma diferença importante entre executar Python no ambiente Linux do WSL e utilizar o interpretador Python do Windows através do WSL.

Também foi estudada a possibilidade de limitações relacionadas com a disponibilização de eventos de entrada entre os dois ambientes.

Esta investigação permitiu compreender que a utilização de uma biblioteca externa depende não apenas da instalação correta, mas também das características do sistema operativo e do ambiente em que o programa é executado.

---

# 3. Análise de Segurança e Medidas de Defesa

Após estudar o funcionamento dos dois tipos de malware, torna-se importante compreender como podemos reduzir os riscos associados a estas ameaças.

## 3.1. Proteção contra Ransomware

Algumas medidas importantes incluem:

- Realizar backups regulares.
- Manter cópias de segurança offline ou isoladas.
- Utilizar antivírus e soluções de proteção atualizadas.
- Manter o sistema operativo e os programas atualizados.
- Evitar abrir anexos suspeitos.
- Não executar programas provenientes de fontes desconhecidas.
- Aplicar o princípio do menor privilégio.
- Monitorizar alterações suspeitas em ficheiros.

## 3.2. Proteção contra Keyloggers

Para reduzir os riscos associados a keyloggers, recomenda-se:

- Utilizar soluções antimalware atualizadas.
- Evitar instalar aplicações desconhecidas.
- Verificar permissões concedidas aos programas.
- Monitorizar processos suspeitos.
- Utilizar autenticação multifator.
- Evitar introduzir credenciais em equipamentos não confiáveis.
- Manter o sistema operativo atualizado.

## 3.3. Importância do Firewall

O firewall desempenha um papel importante na proteção dos sistemas, permitindo controlar o tráfego de rede e restringir comunicações não autorizadas.

Embora não seja uma solução suficiente contra todos os tipos de malware, contribui para reduzir a superfície de ataque.

## 3.4. Importância do Sandboxing

O sandboxing permite executar programas num ambiente isolado, reduzindo a possibilidade de estes afetarem diretamente o sistema principal.

É uma abordagem importante para a análise de comportamentos suspeitos e realização de experiências de segurança.

## 3.5. Conscientização do utilizador

O fator humano continua a representar uma das principais superfícies de ataque.

Por isso, é importante desenvolver hábitos de segurança, como verificar a origem de ficheiros, desconfiar de mensagens suspeitas e evitar partilhar informações sensíveis.

---

# 4. Dificuldades e Aprendizados

Este desafio permitiu compreender que o desenvolvimento de software não consiste apenas em escrever código, mas também em investigar comportamentos inesperados, analisar erros e compreender o ambiente de execução.

Entre as principais dificuldades encontradas, destacam-se:

### 1. Problemas com caminhos de diretórios

Foi identificada uma divergência entre o nome de uma pasta existente e o caminho utilizado no código.

A experiência permitiu compreender melhor o funcionamento de caminhos relativos e a importância da validação de diretórios.

### 2. Diagnóstico de execução

Foi possível perceber que um programa pode terminar sem apresentar erros, mas não executar todas as operações esperadas.

### 3. Diferenças entre Windows e WSL

A utilização de dois ambientes distintos trouxe desafios relacionados com interpretadores Python, bibliotecas e interação com funcionalidades do sistema operativo.

### 4. Utilização de bibliotecas externas

O projeto permitiu explorar a instalação, importação e utilização de bibliotecas Python, compreendendo a importância da compatibilidade entre dependências e ambientes.

### 5. Segurança da informação

O estudo dos dois tipos de malware permitiu compreender melhor os riscos relacionados com a perda de disponibilidade dos dados e a exposição de informações pessoais.

---

# 5. Conclusão

O desenvolvimento deste desafio foi uma oportunidade para aplicar conhecimentos de Python em situações relacionadas com segurança da informação.

Através do estudo de Ransomware e Keylogger, foi possível compreender conceitos de criptografia, manipulação de ficheiros, eventos de teclado e funcionamento de bibliotecas externas.

Um dos principais aprendizados foi a importância do debugging e da análise do ambiente de execução.

Durante os testes, pequenos detalhes, como a diferença no nome de um diretório, foram suficientes para impedir que uma operação produzisse o resultado esperado.

O projeto também reforçou a importância da utilização de ambientes controlados, da proteção dos dados e da implementação de medidas preventivas contra ameaças digitais.

Mais do que reproduzir exemplos apresentados nas aulas, este desafio permitiu desenvolver uma visão mais crítica sobre o funcionamento dos malwares e sobre a importância da cibersegurança.

---

# Autor
JCa12s - Desenvolvedor e Entusiasta na área de analise de segurança

**Desenvolvido como parte do desafio prático da DIOME.**

Área de interesse: Desenvolvimento de Software, Análise de Dados e Segurança da Informação.

Linguagem principal: Python.

## ⚠️ Aviso de Segurança

Este projeto possui finalidade exclusivamente educacional.

A documentação apresenta estudos sobre comportamentos de malware em ambiente controlado. Não se destina à utilização, distribuição ou implementação de ferramentas para comprometer sistemas, recolher informações sem autorização ou causar danos a terceiros.
