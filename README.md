# Projeto de RPA com Python 🤖✉️

Este projeto é uma automação de processos robóticos (RPA) desenvolvida em Python para automatizar a extração de contatos do Google e o 
disparo em massa de e-mails via Gmail.

---

## 📌 O que o código faz

 O script executa automaticamente as seguintes etapas:

1. **Abertura do Navegador:** Inicializa o Google Chrome via comandos de teclado.
2. **Navegação e Reconhecimento de Tela:** Acessa o Gmail e utiliza reconhecimento de imagem (`gmail.png`) ou coordenadas de clique para realizar a navegação.
3. **Exportação de Contatos:** Acessa o Google Contatos e realiza a exportação do arquivo `.csv`.
4. **Tratamento de Dados:** Lê o arquivo `contacts.csv` baixado utilizando a biblioteca **pandas** e limpa colunas vazias.
5. **Automação de E-mails:** Percorre a lista de contatos e envia uma mensagem personalizada para cada e-mail utilizando preenchimento via área de
transferência (**pyperclip**) e atalhos de teclado.

---

## 🛠️ Tecnologias Utilizadas

- **[Python](https://www.python.org/)**: Linguagem principal.
- **[PyAutoGUI](https://pyautogui.readthedocs.io/)**: Automação de comandos de mouse, teclado e reconhecimento de imagem na tela.
- **[Pandas](https://pandas.pydata.org/)**: Leitura e manipulação da base de dados CSV.
- **[Pyperclip](https://pypi.org/project/pyperclip/)**: Manipulação da área de transferência (Ctrl+C / Ctrl+V) para preservar acentuações e formatação do texto.
- **Time** *(módulo nativo)*: Gerenciamento das pausas temporais entre os comandos de tela.

---

## ⚠️ Observações Importantes

> **Atenção:** Como o `pyautogui` utiliza coordenadas exatas da tela (`x`, `y`) e reconhecimento de imagens pré-salvas (`gmail.png`), certifique-se de:
- Ajustar as coordenadas de clique de acordo com a resolução do seu monitor.
- Manter a imagem `gmail.png` na mesma pasta do script.
- Não mexer no mouse nem no teclado enquanto a automação estiver em execução.
