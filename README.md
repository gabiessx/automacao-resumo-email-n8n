# 📬 Automação de Resumo de E-mails com IA (n8n)

Este fluxo no **n8n** automatiza o processo de leitura e resumo de e-mails recebidos no **Gmail**.

## 🔗 Como funciona
1. O n8n intercepta novos e-mails recebidos via Gmail;
2. O conteúdo é enviado para uma **IA** (Google AI Studio), que gera um **resumo do e-mail**;
3. O resumo é enviado para o **Seven.io**, que dispara um **SMS** com o resumo direto no celular.

## 🧠 Tecnologias e integrações
- **n8n** (automação no-code)
- **Gmail API**
- **Google AI Studio API**
- **Seven.io API**

## 💡 Objetivo
O projeto foi criado para agilizar a leitura de e-mails longos, recebendo um resumo prático por mensagem.

## 📁 Export
O fluxo completo pode ser importado no n8n usando o arquivo:
`meu-fluxo-resumo-email.json`

---

👩‍💻 Desenvolvido por [Gabriela Sousa]
