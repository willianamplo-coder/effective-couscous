CHECKLIST INTELIGENTE UNIVERSAL V7

O que mudou nesta versão:
- O app não depende mais da transcrição ao vivo do navegador.
- Ele grava áudio em blocos e transcreve por API da OpenAI.
- Depois a IA cruza a transcrição com as perguntas do checklist e preenche respostas/ações.
- Funciona como PWA em Mac, Windows, Android e iPhone quando hospedado em HTTPS.

Como usar:
1. Hospede a pasta inteira no Netlify.
2. Abra o link HTTPS no celular/computador.
3. Informe sua OpenAI API Key.
4. Clique em Testar API.
5. Clique em Testar microfone.
6. Clique em Iniciar gravação.
7. Ao finalizar, transcreva os blocos.
8. Clique em Preencher com transcrições.
9. Revise as respostas e exporte/imprima.

Formatos de checklist:
- TXT: uma pergunta por linha.
- TXT com tema: Tema; Pergunta.
- CSV simples: Tema; Pergunta.
- JSON: lista de objetos com tema/pergunta.

Observação de segurança:
Esta é uma versão MVP. A API Key fica no navegador. Para uso profissional, crie um backend/servidor para proteger a chave.
