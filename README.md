# Simulação de ransomware e keylogger

Desafio da DIO sobre malware: implementei um ransomware simulado e decidi documentar (sem publicar funcionando) a parte do keylogger. Explico o porquê mais abaixo.

Aviso antes de tudo: isso aqui mexe só em arquivos de teste, dentro da pasta `MALWARE/test_files/`. Não aponta pra nenhum arquivo real, não se espalha e não manda nada pra internet.

## O que testei

Tudo isso foi testado só na minha própria máquina, em ambiente de laboratório, nada fora do comum e nada que saiu daqui:

- Rodei o `ransoware.py` em cima dos arquivos de `test_files/`: ele criptografou certinho e gerou a chave e a nota de resgate.
- Rodei o `descriptografar.py` logo depois, com a mesma chave: os arquivos voltaram exatamente como estavam antes. O ciclo completo funcionou.
- Cheguei a escrever o keylogger (captura de teclado com `pynput`, e a versão com envio por e-mail usando `smtplib`), testando localmente, numa conta de e-mail criada exclusivamente pra isso. Não consegui confirmar o envio funcionando de ponta a ponta: na hora de configurar a conta de teste, o Google pediu uma verificação de identidade que não deu pra completar. De qualquer forma, não ia publicar esse código funcionando, por questão de segurança (explico o motivo na seção abaixo).

## O que tem em `MALWARE/`

- `ransoware.py`: gera uma chave, criptografa os arquivos de `test_files/` com `Fernet` (criptografia simétrica da lib `cryptography`) e cria uma nota de resgate fictícia
- `descriptografar.py`: usa a mesma chave pra reverter, recupera os arquivos originais
- `test_files/`: dois arquivos fictícios pra testar em cima

Pra rodar, precisa de Python 3.9 ou mais novo:

```bash
python -m venv .venv
```

Ativa o ambiente (Windows: `.venv\Scripts\activate`, Linux/macOS: `source .venv/bin/activate`), instala a dependência:

```bash
pip install -r requirements.txt
```

E roda, a partir da pasta `MALWARE/`:

```bash
python ransoware.py
python descriptografar.py
```

O `ransoware.py` cria `chave.key` e uma `LEIA ISSO.txt` com a mensagem de resgate. É só ilustrativo: pede "1 bitcoin pra um endereço X", não é um endereço de verdade e não tem cobrança nenhuma de verdade acontecendo.

## Sobre o keylogger: por que não tem código funcionando aqui

O desafio pede pra programar a captura de teclas, deixar isso furtivo e mandar por e-mail automaticamente. Eu tentei fazer essa parte completa. Escrevi o script usando `pynput` pra capturar teclado e `smtplib` pra mandar o log por e-mail a cada minuto, criei uma conta de e-mail só pra esse teste. Na hora de configurar a conta de teste pra gerar a senha de app, o Google pediu uma verificação de identidade ("Não foi possível confirmar sua identidade") que não consegui completar, e por isso não confirmei o envio do e-mail funcionando de ponta a ponta. De qualquer forma, mesmo que tivesse resolvido o travamento, cheguei à conclusão de que não faz sentido publicar essa parte funcionando.

Por isso, decidi documentar em vez de deixar o código pronto:

- **Captura**: a biblioteca `pynput` tem um `keyboard.Listener`, que registra todo evento de tecla do sistema, de qualquer janela aberta, não só da aplicação que você está usando. Salvando isso num arquivo de texto, e rodando o script com extensão `.pyw` em vez de `.py`, o Windows não abre janela de console nenhuma, então a pessoa não percebe que tem algo rodando.
- **Envio automático**: com `smtplib` e `email.mime.text.MIMEText`, dá pra montar e mandar e-mail direto por SMTP. Combinando com um `threading.Timer`, dá pra agendar isso pra rodar sozinho de tempos em tempos, sem precisar de ação manual nenhuma.

Decidi não deixar esse código no repositório, nem com e-mail nem só a captura, porque mesmo sem o envio automático, ainda seria um keylogger funcional publicado publicamente.

## Defesa e prevenção

### Contra ransomware

A proteção mais importante é backup, de preferência desconectado da rede ou que não pode ser sobrescrito, e testado de vez em quando pra ver se realmente restaura. Além disso: manter sistema e programa atualizado, usar conta sem privilégio de administrador no dia a dia, e desconfiar de anexo e programa de origem desconhecida.

Pra perceber que já está acontecendo: alerta do antivírus, ou um monte de arquivo mudando de extensão de uma vez. Se desconfiar, a resposta certa é isolar o equipamento da rede antes de mexer em qualquer coisa, e só restaurar do backup depois que o problema estiver contido.

### Contra keylogger

Instalar programa só de fonte confiável, manter antivírus atualizado, e de vez em quando ver o que está rodando junto com o sistema. Autenticação multifator ajuda bastante, porque mesmo que a senha vaze, sozinha ela não é suficiente pra entrar em nada. E evitar digitar senha de verdade em computador que não é seu.

Sinal de que pode ter alguma coisa: processo estranho rodando, ou conexão de rede que não devia estar ali. Se suspeitar que foi comprometido, troca a senha num outro dispositivo e derruba as sessões abertas do que pode ter sido afetado.

### Em geral

Firewall controlando o que entra e sai, rodar arquivo suspeito numa sandbox ou máquina virtual isolada antes de confiar nele, dar pra cada coisa só o acesso mínimo que ela precisa, e treinar as pessoas pra reconhecer phishing, porque boa parte desses ataques começa com alguém clicando em algo.

## Referências

- [Documentação oficial do Python](https://docs.python.org/3/)
- [Cryptography (Fernet)](https://cryptography.io/en/latest/fernet/)
- [pynput, no PyPI](https://pypi.org/project/pynput/)
- [smtplib, na documentação do Python](https://docs.python.org/3/library/smtplib.html)

---

Projeto feito pra estudo. Use só no seu ambiente, de forma controlada e com dados fictícios.
